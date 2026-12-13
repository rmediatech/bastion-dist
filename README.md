# Bastion (`v2.1.0`)

![Version](https://img.shields.io/badge/version-v2.1.0-blue)
![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-green)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-green)
![Kernel](https://img.shields.io/badge/kernel-eBPF%20XDP%20%7C%20WFP%2BWinDivert-red)

**Pure L3/L4 Kernel Firewall for Linux & Windows.**

- **Linux:** Executes directly inside the NIC driver queue (`DRV_MODE` with automatic `SKB_MODE` fallback) via eBPF XDP to drop blocklisted IPs/CIDRs, invalid TCP scans, slow and fast port scans, SYN floods, UDP floods, and ICMPv4 floods before packets reach the kernel network stack.
- **Windows:** Runs as a **WFP + WinDivert hybrid** (`wfp+windivert`, with automatic `wfp`-only fallback if `WinDivert.dll` is absent), enforcing kernel-level Windows Filtering Platform CIDR filters alongside real-time L3/L4 flood, scan, and malformed-TCP inspection.

> **Platform Scope:** Live-verified on `x86_64` across **Debian/Ubuntu**, **Arch Linux**, **Alpine Linux (`musl`)**, and **Windows Server 2022 (`x86_64`)**; `aarch64` Linux static binaries are also provided.

---

## Key Capabilities (`v2.1.0`)

- **Zero-Dependency Static Binaries:** Ships as two standalone Linux executables (`bastion-daemon` and `bastion`) with the compiled XDP kernel program embedded directly — no external toolchains or `.so` runtime dependencies on target hosts.
- **Longest-Prefix CIDR Filtering:** Block or allowlist whole prefixes (`203.0.113.0/24`) or hosts (`/32`, `/128`). Allowlist lookups execute before blocklists so management hosts remain reachable.
- **Autonomous Kernel Auto-Bans:**
  - **SYN Flood:** Per-source 1s rate limit (`--syn-pps-limit 50`).
  - **Slow & Fast Port Scans:** Configurable sliding window (`--scan-ports-limit 10`, `--scan-window-secs 60`).
  - **UDP & ICMPv4 Floods:** Per-source 1s PPS rate limits (`--udp-pps-limit 200`, `--icmp-pps-limit 50`).
  - **Invalid TCP Flags:** Instant `XDP_DROP` on Xmas, NULL, `SYN+FIN`, and `SYN+RST` probes.
- **Atomic Rule Persistence:** Permanent manual `allow` and `block` rules persist across daemon restarts in `/var/lib/bastion/rules.json`.

---

## Verified Release Artifacts (`v2.1.0`)

Download from [`GitHub Releases`](https://github.com/rmediatech/bastion-dist/releases/tag/v2.1.0) or [`rmediatech.com/static/bin/`](https://rmediatech.com/static/bin/) and verify with [`SOVEREIGN_RELEASE_KEY.asc`](./SOVEREIGN_RELEASE_KEY.asc) (`4E428019A109578B`) and [`SHA256SUMS`](./SHA256SUMS):

| Artifact | Arch | SHA-256 |
|---|---|---|
| `bastion-2.1.0-x86_64-unknown-linux-musl` | `x86_64` | `bc13456470849e812bfc7782df32d4dbcadccb9240f3482dcd0ab3232cb7f892` |
| `bastion-daemon-2.1.0-x86_64-unknown-linux-musl` | `x86_64` | `9a3ae9d748dec9e2d2771ae20f9264052d0863146b68f432fe82cb92c2868f40` |
| `bastion-2.1.0-aarch64-unknown-linux-musl` | Linux `aarch64` | `c7ad30317bc3b3da27c5c691b48f2a12003d4cf3b4ced332cd5b05e7a87048c8` |
| `bastion-daemon-2.1.0-aarch64-unknown-linux-musl` | Linux `aarch64` | `2c5f6db3602d3de0f3df6eb0b33a20c5f31266e3ae6c29498041df42f9103d3f` |
| `bastion-2.1.0-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `5b9415334a1ca55d47decbc85d5581172ddf05f89f351e5f417c7e4fe3cc7aaf` |
| `bastion-daemon-2.1.0-x86_64-pc-windows-gnu.exe` | Windows `x86_64` | `eb4621ed635c949db0187a7dae00cda2cfdbc068bc0701e99d6fbd6540d425ea` |

---

## Documentation

- [01 — Quickstart & Verification](./docs/01_QUICKSTART.md)
- [02 — Architecture & Kernel Pipeline](./docs/02_ARCHITECTURE.md)
- [03 — XDP Defense & Empirical Verification](./docs/03_XDP_DEFENSE_AND_CRUCIBLE.md)
- [04 — CLI & Operations Reference](./docs/04_CLI_AND_OPERATIONS.md)
- [Security Policy](./SECURITY.md)
- [Changelog](./CHANGELOG.md)
