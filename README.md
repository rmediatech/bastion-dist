# Bastion (`v2.1.0`)

![Version](https://img.shields.io/badge/version-v2.1.0-blue)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-green)
![Static Binary](https://img.shields.io/badge/build-static%20linux-orange)
![XDP](https://img.shields.io/badge/kernel-eBPF%20XDP-red)

**Pure L3/L4 eBPF XDP Kernel Firewall for Linux (`x86_64` & `aarch64`).**

Bastion executes directly inside the Linux NIC driver queue (`DRV_MODE` with automatic `SKB_MODE` fallback) to drop blocklisted IPs/CIDRs, invalid TCP scans, slow and fast port scans, SYN floods, UDP floods, and ICMPv4 floods before packets ever reach the kernel network stack or user space.

> **Platform Scope:** Bastion requires a Linux kernel with eBPF/XDP support (`x86_64` live-verified on Debian/Ubuntu, Arch Linux, and Alpine Linux `musl`; `aarch64` static `musl` binaries also provided). Windows and macOS are not supported.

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
| `bastion-2.1.0-aarch64-unknown-linux-musl` | `aarch64` | `c7ad30317bc3b3da27c5c691b48f2a12003d4cf3b4ced332cd5b05e7a87048c8` |
| `bastion-daemon-2.1.0-aarch64-unknown-linux-musl` | `aarch64` | `2c5f6db3602d3de0f3df6eb0b33a20c5f31266e3ae6c29498041df42f9103d3f` |

---

## Documentation

- [01 — Quickstart & Verification](./docs/01_QUICKSTART.md)
- [02 — Architecture & Kernel Pipeline](./docs/02_ARCHITECTURE.md)
- [03 — XDP Defense & Empirical Verification](./docs/03_XDP_DEFENSE_AND_CRUCIBLE.md)
- [04 — CLI & Operations Reference](./docs/04_CLI_AND_OPERATIONS.md)
- [Security Policy](./SECURITY.md)
- [Changelog](./CHANGELOG.md)
