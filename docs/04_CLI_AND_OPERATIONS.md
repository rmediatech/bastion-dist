# 04 — CLI & Operations

## `bastion-daemon` Reference

```text
bastion-daemon [OPTIONS] --iface <IFACE>
```

| Flag | Default | Description |
|---|---|---|
| `--iface <IFACE>` | *(required)* | Network interface to attach XDP to (e.g., `eth0`, `enp1s0`). |
| `--socket <PATH>` | `/run/bastion/bastion.sock` | Unix Domain Socket path for CLI IPC. |
| `--rules-file <PATH>` | `/var/lib/bastion/rules.json` | JSON persistence file for permanent manual `allow` and `block` CIDRs. |
| `--allow <CIDR>` | *(repeatable)* | Allowlist IP or CIDR (e.g., `--allow 192.0.2.1 --allow 198.51.100.0/24`). |
| `--syn-pps-limit <N>` | `50` | SYN packets/sec threshold per source before auto-ban. |
| `--scan-ports-limit <N>` | `10` | Distinct destination TCP ports within `--scan-window-secs` before auto-ban. |
| `--scan-window-secs <N>` | `60` | Sliding window (seconds) for slow & fast port-scan detection. |
| `--udp-pps-limit <N>` | `200` | UDP packets/sec threshold per source before auto-ban. |
| `--icmp-pps-limit <N>` | `50` | ICMPv4 packets/sec threshold per source before auto-ban. |
| `--ban-secs <N>` | `300` | Default TTL (seconds) for automatic bans. |

---

## `bastion` CLI Reference

Global flags:
- `--socket <PATH>`: Override UDS path (default `/run/bastion/bastion.sock`).
- `--json`: Emit machine-readable JSON for scripting and monitoring.

Subcommands:
- `bastion ping` — Verify daemon liveness over UDS IPC.
- `bastion status` — Show interface, XDP mode (`driver` or `skb`), uptime, packet totals, and per-reason drop counters.
- `bastion rules` — List active bans (CIDR, reason, remaining TTL or `permanent`) and allowlisted CIDRs.
- `bastion block <CIDR> [--secs <N>]` — Block an IP or CIDR (`--secs` sets a temporary TTL; omitting `--secs` creates a permanent rule persisted to `rules.json`).
- `bastion unblock <CIDR>` — Remove a blocked IP or CIDR and update `rules.json`.
- `bastion allow <CIDR>` — Add an allowlisted IP or CIDR and persist it to `rules.json`.

---

## Systemd Unit Example

```ini
[Unit]
Description=Bastion 2.1 eBPF XDP Kernel Firewall
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/bastion-daemon \
  --iface eth0 \
  --allow 192.0.2.10 \
  --rules-file /var/lib/bastion/rules.json
Restart=on-failure
RestartSec=2s

[Install]
WantedBy=multi-user.target
```
