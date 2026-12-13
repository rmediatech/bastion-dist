<p align="center">
  <img src="assets/bastion_emblem.svg" width="220" height="220" alt="Bastion Sovereign Emblem" />
</p>

<h1 align="center">BASTION (<code>bastion-dist</code>) — Pure L3/L4 eBPF XDP Kernel Firewall</h1>

<p align="center">
  <a href="https://github.com/rmediatech/bastion-dist/releases/tag/v2.0.0"><img src="https://img.shields.io/badge/Release-v2.0.0-brightgreen.svg" alt="Release" /></a>
  <a href="https://rmediatech.com"><img src="https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg" alt="Sovereign Lineage: 4E428019A109578B" /></a>
  <a href="https://rmediatech.com/downloads"><img src="https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg" alt="Platform" />
  <img src="https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg" alt="Arch" />
  <a href="SOVEREIGN_RELEASE_KEY.asc"><img src="https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg" alt="Signed" /></a>
  <img src="https://img.shields.io/badge/Privacy-100%25%20Zero--Cloud%20Local%20Custody-success.svg" alt="Privacy" />
  <img src="https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue.svg" alt="License" />
</p>

> **Distribution Hub:** Official Pre-Compiled Static Musl Releases & Cryptographic Verification

## 1. Core Capabilities (`v2.0.0`)

- **Wire-Speed eBPF XDP Kernel Firewall:** Drops blocklisted IPv4/IPv6 addresses, invalid TCP flag combinations (Xmas / NULL / `SYN+FIN` / `SYN+RST`), SYN floods, and port scans directly in the NIC driver before packets reach the Linux TCP/IP stack.
- **Autonomous Auto-Ban with TTL Expiry:** Per-source 1-second sliding-window detection auto-bans offending IPs in kernel BPF maps and automatically reaps expired bans.
- **Zero-Dependency Static Musl Binaries:** `bastion-daemon` (`1.6 MB`) embeds the compiled `bastion-ebpf` kernel bytecode directly — no external `.so` libraries and no separate `.ebpf` file required.

## 2. Pre-Compiled Binary Matrix (`v2.0.0`)

| Binary | Arch | Size | SHA-256 | Download |
| --- | --- | --- | --- | --- |
| `bastion-daemon` | `x86_64-musl` | 1.6 MB | `4165d0e8959fabb53be8b028f516514bf0b585e89b7a8df76631f093a111712d` | [Download](https://rmediatech.com/static/bin/bastion-daemon-2.0.0-x86_64-unknown-linux-musl) |
| `bastion` CLI | `x86_64-musl` | 1.2 MB | `c4b7ba68859f6691055772d4aef2a02b5b8601590f64e9ea97119da5cc356b9c` | [Download](https://rmediatech.com/static/bin/bastion-2.0.0-x86_64-unknown-linux-musl) |
| `bastion-daemon` | `aarch64-musl` | 1.4 MB | `f657d4e45c3a4f0de288fa59cd0f465450c85316623734e233173c28c57b479f` | [Download](https://rmediatech.com/static/bin/bastion-daemon-2.0.0-aarch64-unknown-linux-musl) |
| `bastion` CLI | `aarch64-musl` | 916 KB | `4317fd1f116df52b2875d52f935b26fc82bdedffa2c6fcc6bdb9ccc3c885dc56` | [Download](https://rmediatech.com/static/bin/bastion-2.0.0-aarch64-unknown-linux-musl) |

### Quick Install (`x86_64`)

```sh
curl -fsSL https://rmediatech.com/static/bin/bastion-daemon-2.0.0-x86_64-unknown-linux-musl -o bastion-daemon
curl -fsSL https://rmediatech.com/static/bin/bastion-2.0.0-x86_64-unknown-linux-musl -o bastion
chmod +x bastion bastion-daemon
sudo mv bastion bastion-daemon /usr/local/bin/

# Start the XDP kernel firewall (allowlist your own IP so you never lock yourself out)
sudo bastion-daemon --iface eth0 --allow 192.168.1.1 --syn-pps-limit 50 --scan-ports-limit 10 --ban-secs 300
```

## 3. Fast Commands

```sh
bastion ping
bastion status
bastion status --json
bastion rules
bastion block 203.0.113.9 --secs 3600
bastion unblock 203.0.113.9
bastion allow 198.51.100.10
```

## 4. Cryptographic Provenance (`SOVEREIGN-SIGN-01`)

All releases are dual-signed (`SHA256SUMS` + OpenPGP Key `4E428019A109578B`):

```sh
curl -fsSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import
gpg --verify SHA256SUMS.asc SHA256SUMS && sha256sum -c SHA256SUMS --ignore-missing
```
