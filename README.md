# Micro-SOC Home Lab

A Raspberry Pi 5 (8GB) built into a small Security Operations Centre (SOC) for my home network. It does DNS filtering, metrics monitoring, central log collection, intrusion detection with automatic blocking, and alerts to Discord. I built it as hands-on practice for SOC and incident response work.

![SOC Overview dashboard](dashboard.png.png)

## Architecture

```mermaid
flowchart LR
    Laptop -->|DNS queries| PiHole[Pi-hole]
    Laptop -->|SSH| SSHD[sshd on the Pi]
    SSHD --> Journal[systemd journal]
    Journal --> Alloy[Grafana Alloy] --> Loki
    NodeExp[Node Exporter] --> Prometheus
    Loki --> Grafana
    Prometheus --> Grafana
    Journal --> CrowdSec
    CrowdSec -->|ban| Bouncer[nftables firewall bouncer]
    CrowdSec -->|alert| Discord
```

## The stack

| Tool | What it does |
|---|---|
| Pi-hole | Filters DNS to block ads and trackers, and logs every query |
| Node Exporter | Exposes the Pi's hardware and OS metrics (CPU, memory, temperature) |
| Prometheus | Scrapes and stores those metrics every 15 seconds |
| Grafana Alloy | Reads the systemd journal and ships the logs to Loki |
| Loki | Stores the logs and makes them searchable with LogQL |
| Grafana | Dashboards for metrics and logs ("SOC Overview") |
| CrowdSec | Spots attack patterns in the logs, such as SSH brute force, and decides on bans |
| CrowdSec firewall bouncer (nftables) | Enforces those bans in the Pi's firewall |
| Discord webhook | Sends an alert whenever CrowdSec bans an IP |

The monitoring tools run as a Docker stack managed in Portainer (see `docker-compose.yml`). CrowdSec is installed natively on the Pi because it needs direct access to the system logs and the firewall.

## Hardening

- **SSH keys only:** Ed25519 key with a passphrase. Password login is disabled in `/etc/ssh/sshd_config.d/00-no-passwords.conf`, and the config is checked with `sshd -t` before restarting.
- **Persistent logging:** the systemd journal is kept on disk, so logs survive a reboot and can be investigated later.
- **CrowdSec:** the linux, sshd and whitelist-good-actors collections, plus the community blocklist, so IPs attacking other CrowdSec users are blocked before they reach me.
- **Not exposed to the internet:** the router blocks incoming connections, so the attack surface is limited to my home network.

## Incident report: simulated SSH brute force

**Summary:** I ran a controlled SSH brute-force attack against the Pi from my own laptop to check the detection and response pipeline from start to finish.

**Setup:** The attack ran over IPv6 to `homelab.local`. A separate "rescue" SSH session stayed open over IPv4, so I couldn't lock myself out when the ban landed.

**Detection:** CrowdSec matched the scenario `crowdsecurity/ssh-slow-bf` after 14 events (alert ID 6).

**Response:** The nftables bouncer automatically banned the attacking address `2a00:23c7:xxxx:xxxx::/redacted` for 4 hours. I confirmed the ban with `cscli decisions list`, then removed it with `cscli decisions delete`.

**Alerting:** I replayed the alert with `cscli notifications reinject 6` and confirmed it arrived in Discord with the IP, scenario and ban length.

**Findings and lessons learned:**
- **IPv6 rotation:** Windows rotates temporary IPv6 addresses, so an attacker could get round a single-address ban. Banning the whole /64 prefix closes that gap.
- **Follow-up hardening:** after the test, I disabled password authentication entirely. Brute force can no longer succeed, and CrowdSec stays in place for defence in depth and visibility.
- **Log volume vs events:** over 7 days, Grafana showed 19 successful and 45 failed SSH login log lines. That's more than CrowdSec's 14 events because a single failed attempt writes several log lines. It's worth knowing which source you're counting from.

## Secrets handling

This repo contains no live credentials. The real CrowdSec notification config (`http.yaml`) holds a Discord webhook URL, which would let anyone post into my alert channel, so only a sanitised copy is published as `http.example.yaml`, with the URL replaced by a placeholder. Private SSH keys never leave the laptop. I also checked `docker-compose.yml` for passwords before uploading.

## Repo contents

| File | Purpose |
|---|---|
| `docker-compose.yml` | Monitoring stack: Node Exporter, Prometheus, Grafana, Loki, Alloy |
| `prometheus.yml` | Prometheus scrape targets |
| `config.alloy` | Alloy pipeline from the systemd journal to Loki |
| `profiles.yaml` | CrowdSec remediation profile with Discord notifications turned on |
| `http.example.yaml` | Sanitised Discord notification template |
| `dashboard.png.png` | SOC Overview dashboard |

## Skills demonstrated

Linux administration, Docker and Portainer, metrics and log pipelines, LogQL queries, intrusion detection and automated response, SSH hardening, detection testing (purple teaming), alerting, incident write-up, and secrets hygiene.

## Next steps

- Self-hosted password manager (Vaultwarden)
- Pi-hole for the whole network, through DHCP
- Send Pi-hole logs to Loki
- Show CrowdSec bans on the Grafana dashboard
