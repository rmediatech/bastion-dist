# 01 — Quickstart

**Bastion 2.1.0** is a standalone, zero-cloud **L3/L4 eBPF XDP kernel firewall** for Linux. It ships as two static binaries (`bastion-daemon` and `bastion`) with the XDP kernel program embedded directly inside `bastion-daemon`.

---

## 1. Download & Verify

Fetch the static binaries for your architecture (`x86_64` or `aarch64`) along with the Sovereign Release Key (`4E428019A109578B`):

```sh
curl -fsSLO https://rmediatech.com/static/bin/bastion-daemon-2.1.0-x86_64-unknown-linux-musl
curl -fsSLO https://rmediatech.com/static/bin/bastion-daemon-2.1.0-x86_64-unknown-linux-musl.sha256
curl -fsSLO https://rmediatech.com/static/bin/bastion-daemon-2.1.0-x86_64-unknown-linux-musl.asc

curl -fsSLO https://rmediatech.com/static/bin/bastion-2.1.0-x86_64-unknown-linux-musl
curl -fsSLO https://rmediatech.com/static/bin/bastion-2.1.0-x86_64-unknown-linux-musl.sha256
curl -fsSLO https://rmediatech.com/static/bin/bastion-2.1.0-x86_64-unknown-linux-musl.asc

# Verify SHA-256 checksums
sha256sum -c bastion-daemon-2.1.0-x86_64-unknown-linux-musl.sha256
sha256sum -c bastion-2.1.0-x86_64-unknown-linux-musl.sha256

# Verify detached GPG signature (key 4E428019A109578B)
gpg --import SOVEREIGN_RELEASE_KEY.asc
gpg --verify bastion-daemon-2.1.0-x86_64-unknown-linux-musl.asc bastion-daemon-2.1.0-x86_64-unknown-linux-musl
gpg --verify bastion-2.1.0-x86_64-unknown-linux-musl.asc bastion-2.1.0-x86_64-unknown-linux-musl
```

Install system-wide:

```sh
sudo install -m 0755 bastion-daemon-2.1.0-x86_64-unknown-linux-musl /usr/local/bin/bastion-daemon
sudo install -m 0755 bastion-2.1.0-x86_64-unknown-linux-musl /usr/local/bin/bastion
```

---

## 2. Arm the Kernel Firewall

Always allowlist your management host/subnet first with `--allow` so you never lock yourself out:

```sh
sudo bastion-daemon \
  --iface eth0 \
  --allow 192.0.2.10 \
  --syn-pps-limit 50 \
  --scan-ports-limit 10 \
  --scan-window-secs 60 \
  --udp-pps-limit 200 \
  --icmp-pps-limit 50 \
  --ban-secs 300 \
  --rules-file /var/lib/bastion/rules.json
```

`bastion-daemon` automatically attempts **Native Driver Mode (`DRV_MODE`)** and falls back to **Generic SKB Mode (`SKB_MODE`)** if the NIC driver does not support native XDP.

---

## 3. Inspect & Control

```sh
# Check live XDP attachment mode and drop counters
bastion status

# List active bans and allowlisted CIDRs
bastion rules

# Block an abusive /24 prefix for 1 hour
bastion block 203.0.113.0/24 --secs 3600

# Permanently block a hostile CIDR (saved to rules.json)
bastion block 198.51.100.0/24

# Remove a block
bastion unblock 198.51.100.0/24

# Machine-readable JSON output
bastion --json status
```

---

## 4. Windows Quickstart (`x86_64`)

1. Download `bastion-daemon-2.1.0-x86_64-pc-windows-gnu.exe` and `bastion-2.1.0-x86_64-pc-windows-gnu.exe` (plus `.sha256` / `.asc`), and optionally place `WinDivert.dll` + `WinDivert64.sys` alongside `bastion-daemon.exe` for full L3/L4 flood/scan auto-banning (`wfp+windivert` mode; without them it runs in `wfp` kernel CIDR mode).
2. Run in an elevated PowerShell / Administrator prompt:

```powershell
.\bastion-daemon.exe --allow 192.0.2.10 --rules-file C:\ProgramData\bastion\rules.json
.\bastion.exe status
.\bastion.exe block 203.0.113.0/24 --secs 3600
```
