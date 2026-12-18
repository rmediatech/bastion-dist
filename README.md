# Bastion (`v2.1.1`)

![Version](https://img.shields.io/badge/version-v2.1.1-blue)
![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-green)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-green)
![Kernel](https://img.shields.io/badge/kernel-eBPF%20XDP%20%7C%20WFP%2BWinDivert-red)

**Pure L3/L4 Kernel Firewall for Linux & Windows.**

- **Linux:** Executes directly inside the NIC driver queue (`DRV_MODE` with automatic `SKB_MODE` fallback) via eBPF XDP to drop blocklisted IPs/CIDRs, invalid TCP scans, slow and fast port scans, SYN floods, UDP floods, and ICMPv4 floods before packets reach the kernel network stack.
- **Windows:** Runs as a **WFP + WinDivert hybrid** (`wfp+windivert`, with automatic `wfp`-only fallback if `WinDivert.dll` is absent), enforcing kernel-level Windows Filtering Platform CIDR filters alongside real-time L3/L4 flood, scan, and malformed-TCP inspection.

> **Platform Scope:** Live-verified on `x86_64` across **Debian/Ubuntu**, **Arch Linux**, **Alpine Linux (`static-linux`)**, and **Windows Server 2022 (`x86_64`)**; `aarch64` Linux static binaries are also provided.

---

## Key Capabilities (`v2.1.1`)

- **Zero-Dependency Static Binaries:** Ships as two standalone Linux executables (`bastion-daemon` and `bastion`) with the compiled XDP kernel program embedded directly — no external toolchains or `.so` runtime dependencies on target hosts.
- **Longest-Prefix CIDR Filtering:** Block or allowlist whole prefixes (`203.0.113.0/24`) or hosts (`/32`, `/128`). Allowlist lookups execute before blocklists so management hosts remain reachable.
- **Autonomous Kernel Auto-Bans:**
  - **SYN Flood:** Per-source 1s rate limit (`--syn-pps-limit 50`).
  - **Slow & Fast Port Scans:** Configurable sliding window (`--scan-ports-limit 10`, `--scan-window-secs 60`).
  - **UDP & ICMPv4 Floods:** Per-source 1s PPS rate limits (`--udp-pps-limit 200`, `--icmp-pps-limit 50`).
  - **Invalid TCP Flags:** Instant `XDP_DROP` on Xmas, NULL, `SYN+FIN`, and `SYN+RST` probes.
- **Atomic Rule Persistence:** Permanent manual `allow` and `block` rules persist across daemon restarts in `/var/lib/bastion/rules.json`.

---

## Verified Release Artifacts (`v2.1.1`)

Download from [`GitHub Releases`](https://github.com/rmediatech/bastion-dist/releases/tag/v2.1.1) or [`rmediatech.com/static/bin/`](https://rmediatech.com/static/bin/) and verify with [`SOVEREIGN_RELEASE_KEY.asc`](./SOVEREIGN_RELEASE_KEY.asc) (`4E428019A109578B`) and [`SHA256SUMS`](./SHA256SUMS):

| Artifact | Arch | SHA-256 |
|---|---|---|
| `bastion-2.1.1-x86_64-unknown-linux-musl` | `x86_64` | `d96d1b9a9593e532f79967143459d9daa41caebd2ce72e6f9d94a9e5feac0547` |
| `bastion-daemon-2.1.1-x86_64-unknown-linux-musl` | `x86_64` | `adfc11a179958277e9de13faab5a5e70ce914abdd3841a1b85571064a2f23f7a` |
| `bastion-2.1.1-aarch64-unknown-linux-musl` | Linux `aarch64` | `e0c976a59f8f2bea9eb6ca8a4b488e490e547aed1c86b98d1d5f3658e72cdb76` |
| `bastion-daemon-2.1.1-aarch64-unknown-linux-musl` | Linux `aarch64` | `694ff8cafe2dda9521ba9e55a7c71e3f8206c636f0a516d5abbfef110e4809ae` |
| `bastion-2.1.1-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `e92aa4a21e71a4a3763a30623e6322efbb88b5baefee340204e8fde030da6c8a` |
| `bastion-daemon-2.1.1-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `0cd0d3a056ac11af74cfc0dbe149cffd4b80cc847a4bfa3f623c2254a27eefbc` |

---

## Documentation

- [01 — Quickstart & Verification](./docs/01_QUICKSTART.md)
- [02 — Architecture & Kernel Pipeline](./docs/02_ARCHITECTURE.md)
- [03 — XDP Defense & Empirical Verification](./docs/03_XDP_DEFENSE_AND_CRUCIBLE.md)
- [04 — CLI & Operations Reference](./docs/04_CLI_AND_OPERATIONS.md)
- [Security Policy](./SECURITY.md)
- [Changelog](./CHANGELOG.md)


---

## 🛡️ License & Provenance

Dual-licensed under [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE). Copyright © 2026 RMediaTech LLC. Cryptographically sealed by RMediaTech LLC (`4E428019A109578B`).
