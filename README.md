# Bastion (`v2.1.2`)

![Version](https://img.shields.io/badge/version-v2.1.2-blue)
![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-green)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-green)
![Kernel](https://img.shields.io/badge/kernel-eBPF%20XDP%20%7C%20WFP%2BWinDivert-red)

**Pure L3/L4 Kernel Firewall for Linux & Windows.**

- **Linux:** Executes directly inside the NIC driver queue (`DRV_MODE` with automatic `SKB_MODE` fallback) via eBPF XDP to drop blocklisted IPs/CIDRs, invalid TCP scans, slow and fast port scans, SYN floods, UDP floods, and ICMPv4 floods before packets reach the kernel network stack.
- **Windows:** Runs as a **WFP + WinDivert hybrid** (`wfp+windivert`, with automatic `wfp`-only fallback if `WinDivert.dll` is absent), enforcing kernel-level Windows Filtering Platform CIDR filters alongside real-time L3/L4 flood, scan, and malformed-TCP inspection.

> **Platform Scope:** Live-verified on `x86_64` across **Debian/Ubuntu**, **Arch Linux**, **Alpine Linux (`static-linux`)**, and **Windows Server 2022 (`x86_64`)**; `aarch64` Linux static binaries are also provided.

---

## Key Capabilities (`v2.1.2`)

- **Zero-Dependency Static Binaries:** Ships as two standalone Linux executables (`bastion-daemon` and `bastion`) with the compiled XDP kernel program embedded directly — no external toolchains or `.so` runtime dependencies on target hosts.
- **Longest-Prefix CIDR Filtering:** Block or allowlist whole prefixes (`203.0.113.0/24`) or hosts (`/32`, `/128`). Allowlist lookups execute before blocklists so management hosts remain reachable.
- **Autonomous Kernel Auto-Bans:**
  - **SYN Flood:** Per-source 1s rate limit (`--syn-pps-limit 50`).
  - **Slow & Fast Port Scans:** Configurable sliding window (`--scan-ports-limit 10`, `--scan-window-secs 60`).
  - **UDP & ICMPv4 Floods:** Per-source 1s PPS rate limits (`--udp-pps-limit 200`, `--icmp-pps-limit 50`).
  - **Invalid TCP Flags:** Instant `XDP_DROP` on Xmas, NULL, `SYN+FIN`, and `SYN+RST` probes.
- **Atomic Rule Persistence:** Permanent manual `allow` and `block` rules persist across daemon restarts in `/var/lib/bastion/rules.json`.

---

## Verified Release Artifacts (`v2.1.2`)

Download from [`GitHub Releases`](https://github.com/rmediatech/bastion-dist/releases/tag/v2.1.2) or [`rmediatech.com/static/bin/`](https://rmediatech.com/static/bin/) and verify with [`SOVEREIGN_RELEASE_KEY.asc`](./SOVEREIGN_RELEASE_KEY.asc) (`4E428019A109578B`) and [`SHA256SUMS`](./SHA256SUMS):

| Artifact | Arch | SHA-256 |
|---|---|---|
| `bastion-2.1.2-x86_64-unknown-linux-musl` | `x86_64` | `0333c395a6b97e664ac29e07f0b9a822063176e115f2c2ed8320df94581058ff` |
| `bastion-daemon-2.1.2-x86_64-unknown-linux-musl` | `x86_64` | `a6a3414ddf10af10e71ce78c5dbfecff623d669b15ac62042a4c91cd45837a5d` |
| `bastion-2.1.2-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `32bea2ba4612ffde9ebaffeaedaf16be2516127af198a6f560e287e1d953227e` |
| `bastion-daemon-2.1.2-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `8133c7eeb06f15ffe1e9e3f653c8388cd8a15a7f91ef6d0142204ea448e22739` |

---

## Documentation

- [01 — Quickstart & Verification](./docs/01_QUICKSTART.md)
- [02 — Architecture & Kernel Pipeline](./docs/02_ARCHITECTURE.md)
- [03 — XDP Defense & Empirical Verification](./docs/03_XDP_DEFENSE_AND_CRUCIBLE.md)
- [04 — CLI & Operations Reference](./docs/04_CLI_AND_OPERATIONS.md)
- [Security Policy](./SECURITY.md)
- [Changelog](./CHANGELOG.md)

---

## 📦 Verified Downloads, Companions & XDP Wire Receipts

* **OS-Auto-Detected Signed Binaries:** Grab dual-signed (`4E428019A109578B`) Linux Musl & Windows `.exe` builds—plus optional `sovereign-telemetry` (`v0.2.1`) and `sovereign-ledger` (`v0.3.0`) CLI companions—at [rmediatech.com/downloads](https://rmediatech.com/downloads).
* **Live XDP `scapy` Siege (`v2.1.2`):** Verified in XDP `driver` mode against `LAND`, Xmas (`FPU`), Null, `SYN+FIN`, out-of-bounds `URG`, and 15-port `SYN` scans (`12 invalid_tcp`, `1 port_scan` auto-ban, `6 blocklist` drops)—follow-up attacker connections dropped at XDP while allowlisted traffic continued at `200 OK`.

---

## 🛡️ License & Provenance

Dual-licensed under [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE). Copyright © 2026 RMediaTech LLC. Cryptographically sealed by RMediaTech LLC (`4E428019A109578B`).
