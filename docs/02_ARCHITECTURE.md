# 02 — Architecture

Bastion 2.1.0 separates the **kernel data plane** from the **user-space control plane**, shipping as two zero-dependency static Linux binaries.

---

## Component Overview

| Component | Responsibility |
|---|---|
| **Kernel XDP Data Plane** | Embedded directly inside `bastion-daemon`. Inspects incoming L2/L3/L4 frames at the NIC driver queue before `sk_buff` allocation. |
| **`bastion-daemon`** | Control-plane daemon managing Driver/SKB attachment, longest-prefix CIDR maps, `/var/lib/bastion/rules.json` persistence, TTL ban reaping, and local Unix Domain Socket IPC (`/run/bastion/bastion.sock`). |
| **`bastion`** | Operator CLI (`ping`, `status`, `rules`, `block`, `unblock`, `allow`, `--json`). |

---

## Kernel Packet Decision Pipeline

```mermaid
flowchart TD
    PKT["Incoming NIC Frame"] --> ETH{"Ethernet + IPv4/IPv6?"}
    ETH -- "No / Non-IP" --> PASS1["XDP_PASS"]
    ETH -- "IPv4 / IPv6" --> ALLOW{"In Allowlist CIDR Trie?"}
    ALLOW -- "Yes" --> PASS2["XDP_PASS (Allowlist Precedence)"]
    ALLOW -- "No" --> BLOCK{"In Blocklist CIDR Trie?"}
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

## Kernel Map Design

- **Longest-Prefix CIDR Tries (IPv4 & IPv6):** Support both single-host (`/32`, `/128`) and subnet (`/24`, `/16`, `/64`) rules. Because allowlist evaluation runs *before* blocklist evaluation, an allowlisted management `/32` remains reachable even when its surrounding `/24` is blocked.
- **Port-Scan & SYN Sliding-Window Map:** Tracks per-source 1-second SYN rate independently from the configurable slow port-scan window (default `60s`) and destination port tracking.
- **UDP & ICMPv4 Rate Map:** Tracks per-source 1-second packet-per-second rates for UDP and ICMPv4 traffic.
- **Per-CPU Telemetry Array:** Lock-free per-CPU packet and drop counters aggregated by `bastion-daemon`.
