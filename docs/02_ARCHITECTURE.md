# 02 — Architecture

Bastion 2.1.0 follows a strict **4-crate One-Job-Principle (OJP)** design with zero dynamic library dependencies and zero external runtime files.

---

## Crate Layout

| Crate | Responsibility |
|---|---|
| `bastion-common` | `#[repr(C)]` kernel/userspace ABI (`DefenseConfig`, `BanEntry`, `SourceTrack`, `FloodTrack`, `Telemetry`) and Unix Domain Socket IPC messages (`Request`, `Response`, `StatusSnapshot`, `RuleInfo`). |
| `ebpf` (`bastion-ebpf`) | `#![no_std]` eBPF XDP kernel program (`bpfel-unknown-none`) executing directly on incoming frames at the NIC driver queue. |
| `bastion-daemon` | Static `musl` control-plane daemon embedding `bastion-ebpf` via `include_bytes_aligned!`, managing Driver/SKB attachment, `LpmTrie` CIDR maps, `/var/lib/bastion/rules.json` persistence, TTL ban reaping, and UDS IPC (`/run/bastion/bastion.sock`). |
| `bastion` (`bastion-cli`) | Static `musl` operator CLI (`ping`, `status`, `rules`, `block`, `unblock`, `allow`, `--json`). |

---

## Kernel Packet Decision Pipeline

Every incoming Ethernet frame passes through the XDP pipeline in nanoseconds before Linux allocates an `sk_buff`:

```mermaid
flowchart TD
    PKT["Incoming NIC Frame"] --> ETH{"Ethernet + IPv4/IPv6?"}
    ETH -- "No / Non-IP" --> PASS1["XDP_PASS"]
    ETH -- "IPv4 / IPv6" --> ALLOW{"In ALLOW_V4 / ALLOW_V6 LpmTrie?"}
    ALLOW -- "Yes" --> PASS2["XDP_PASS (Allowlist Precedence)"]
    ALLOW -- "No" --> BLOCK{"In BLOCK_V4 / BLOCK_V6 LpmTrie?"}
    BLOCK -- "Yes & Not Expired" --> DROP1["XDP_DROP (blocklist)"]
    BLOCK -- "No / Expired" --> L4{"L4 Protocol"}
    L4 -- "TCP" --> FLAGS{"Invalid Flags? (Xmas/NULL/SYN+FIN/SYN+RST)"}
    FLAGS -- "Yes" --> DROP2["XDP_DROP (invalid_tcp)"]
    FLAGS -- "No" --> SCAN{"Distinct Ports > scan_ports_limit in scan_window_secs?"}
    SCAN -- "Yes" --> BAN1["Auto-Ban /32 + XDP_DROP (port_scan)"]
    SCAN -- "No" --> SYN{"SYN Rate > syn_pps_limit in 1s?"}
    SYN -- "Yes" --> BAN2["Auto-Ban /32 + XDP_DROP (syn_flood)"]
    SYN -- "No" --> PASS3["XDP_PASS"]
    L4 -- "UDP" --> UDP{"UDP Rate > udp_pps_limit in 1s?"}
    UDP -- "Yes" --> BAN3["Auto-Ban /32 + XDP_DROP (udp_flood)"]
    UDP -- "No" --> PASS4["XDP_PASS"]
    L4 -- "ICMPv4" --> ICMP{"ICMP Rate > icmp_pps_limit in 1s?"}
    ICMP -- "Yes" --> BAN4["Auto-Ban /32 + XDP_DROP (icmp_flood)"]
    ICMP -- "No" --> PASS5["XDP_PASS"]
```

---

## Key Kernel Map Design (`ebpf/src/maps.rs`)

- **`ALLOW_V4` / `BLOCK_V4` / `BLOCK_V6` (`LpmTrie`)**: Longest-prefix match trees supporting both single-host (`/32`, `/128`) and subnet (`/24`, `/16`, `/64`) rules. Because `ALLOW_V4` is evaluated *before* `BLOCK_V4`, an allowlisted management `/32` remains reachable even when its surrounding `/24` is blocked.
- **`SOURCE_TRACK` (`HashMap<u32, SourceTrack>`)**: Tracks per-source 1-second SYN rate (`syn_window_ns`) independently from the configurable slow port-scan window (`scan_window_ns`, default `60s`) and a 64-bit port-bucket bitmap.
- **`FLOOD_TRACK` (`HashMap<u32, FloodTrack>`)**: Tracks per-source 1-second UDP and ICMPv4 packet-per-second rates.
- **`TELEMETRY` (`PerCpuArray<Telemetry>`)**: Lock-free per-CPU packet and drop counters aggregated by `bastion-daemon`.
