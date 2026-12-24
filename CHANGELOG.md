# 📋 Changelog

All notable changes to **Bastion** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---


## [2.1.2] - 2026-12-23

* **Control socket (`UDS`) hardening**: Locked `bastion-daemon`'s Unix socket to `0o600`, added a concurrency semaphore, and enforced read/write timeouts so a stalled client can't hang IPC.
* **IPv6 `ALLOW_V6` parity**: Fixed longest-prefix allowlist evaluation for IPv6 so allowlisted `/128` or `/64` hosts stay reachable when a surrounding `/48` or `/32` is banned.
* **What we threw at it**: Workspace + binary/IPC crucible tests; live XDP driver-mode test on Ubuntu 24.04 dropped `scapy` Xmas-flag (`FPU`) packets (`invalid_tcp`) and auto-banned an `nmap -sS` port scan (`port_scan`) while keeping allowlisted traffic flowing. Dual-signed Linux Musl & Windows `.exe` binaries (`4E428019A109578B`) plus optional `sovereign-telemetry` (`v0.2.1`) and `sovereign-ledger` (`v0.3.0`) CLI companions are available at `https://rmediatech.com/downloads`.

## [2.1.1] - 2026-12-17

- **Sovereign PAL Integration:** Migrated bastion-daemon monotonic clock to zero-libc sovereign-pal; dual-signed musl Linux & Windows x86_64 binaries.

## [2.1.0] - 2026-12-13

### CIDR Filtering, Slow Port-Scan Window, UDP/ICMP Flood Auto-Ban & Rule Persistence

- **Longest-Prefix CIDR Filtering:** Upgraded IPv4/IPv6 blocklists and allowlists to full CIDR prefix matching (`bastion block 203.0.113.0/24`, `bastion allow 192.0.2.0/24`). Allowlist evaluation runs before blocklist evaluation so allowlisted hosts remain reachable even if their surrounding `/24` is blocked.
- **Slow Port-Scan Window (`--scan-window-secs 60`):** Decoupled port-scan tracking from the 1-second SYN window, catching slow probes across a configurable 60-second sliding window.
- **UDP & ICMPv4 Flood Auto-Ban (`--udp-pps-limit 200`, `--icmp-pps-limit 50`):** Added per-source 1-second PPS rate tracking for UDP and ICMPv4 packets with automatic TTL banning (`udp_flood`, `icmp_flood`).
- **Atomic Rule Persistence (`--rules-file /var/lib/bastion/rules.json`):** Permanent manual `allow` and `block` CIDR rules survive `bastion-daemon` restarts.
- **Windows Hybrid Engine (`wfp+windivert`):** Native Windows Filtering Platform kernel CIDR filters paired with WinDivert L3/L4 flood/scan/invalid-TCP inspection and Named Pipe (`\\.\pipe\bastion`) CLI IPC (`wfp`-only fallback if `WinDivert.dll` is absent).
- **Live Verification:** Confirmed 100% attacker drop and 0% allowlisted host loss across slow port scans, ICMPv4 floods, UDP floods, `/24` CIDR blocks with `/32` allowlist precedence, and daemon restart persistence on Linux (`Debian`, `Arch`, `Alpine static-linux`) and Windows Server 2022.

## [2.0.0] - 2026-12-12

### Ground-Up Rebuild — Pure L3/L4 eBPF XDP Kernel Firewall

- **Architecture Simplification:** Rebuilt from the ground up as a focused L3/L4 eBPF XDP kernel firewall with zero external runtime dependencies.
- **Standalone Static Binaries:** `bastion-daemon` embeds the compiled XDP kernel program directly, supporting Driver-mode attachment with automatic SKB fallback, invalid TCP flag filtering (Xmas/NULL/SYN+FIN/SYN+RST), SYN flood and port-scan auto-banning with TTL expiry, IPv4/IPv6 blocklists, and local Unix Domain Socket CLI control.
