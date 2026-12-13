# 03 — XDP Defense & Empirical Verification

Bastion 2.1.0 is verified against live adversarial traffic in an isolated virtualized testbed in **Driver XDP Mode**.

---

## Defense Thresholds & Defaults

| Mechanism | CLI Flag | Default | Action |
|---|---|---|---|
| **SYN Flood** | `--syn-pps-limit` | `50` pps / 1s | Auto-ban `/32` for `--ban-secs`, increment `syn_flood` |
| **Port Scan (Fast & Slow)** | `--scan-ports-limit` / `--scan-window-secs` | `10` ports / `60s` | Auto-ban `/32` for `--ban-secs`, increment `port_scan` |
| **UDP Flood** | `--udp-pps-limit` | `200` pps / 1s | Auto-ban `/32` for `--ban-secs`, increment `udp_flood` |
| **ICMPv4 Flood** | `--icmp-pps-limit` | `50` pps / 1s | Auto-ban `/32` for `--ban-secs`, increment `icmp_flood` |
| **Invalid TCP Flags** | *(always on)* | Xmas / NULL / SYN+FIN / SYN+RST | Immediate `XDP_DROP`, increment `invalid_tcp` |
| **Auto-Ban TTL** | `--ban-secs` | `300s` | Reaped automatically by `bastion-daemon` |

---

## Live Verification Summary (`v2.1.0`)

All checks were executed against a live interface running `bastion-daemon` in `xdp=driver` mode with `--allow 192.0.2.1`:

1. **Slow Port Scan (`12` TCP ports spaced `0.5s` apart, `6s` total):**
   - Triggered `port_scan` auto-ban on the attacker `/32`.
   - Attacker observed **100% packet loss** (`3/3` probes dropped); allowlisted host observed **0% packet loss** (`0.283ms` avg RTT).
2. **ICMPv4 Flood (`500` pps > `50` pps threshold):**
   - Triggered `icmp_flood` auto-ban; attacker observed **100% packet loss**.
3. **UDP Flood (`1000` pps > `200` pps threshold):**
   - Triggered `udp_flood` auto-ban; attacker observed **100% packet loss**.
4. **CIDR Block (`/24`) + Allowlist Precedence + Restart Persistence:**
   - `bastion block 198.51.100.0/24` blocked all hosts in `/24` (**100% loss**) while an allowlisted `/32` inside the same prefix retained **0% loss**.
   - Restarting `bastion-daemon` reloaded the permanent `/24` rule automatically from `rules.json`.
5. **Invalid TCP Flags & SYN Flood (`v2.0.0` baseline carried forward):**
   - Invalid TCP flag frames dropped silently (`invalid_tcp`); SYN flood auto-banned (`syn_flood`).

---

## Cross-Platform `x86_64` Verification (`v2.1.0`)

- **Arch Linux (`7.2.11-arch1-1`, `glibc`):** Armed in `xdp=driver` mode; verified `ping`, `status`, `/24` CIDR `block`, `rules`, and `unblock`.
- **Alpine Linux (`7.3.7-1-virt`, `static-linux`):** Armed in `xdp=driver` mode with zero `glibc` dependencies; verified `ping`, `status`, `/24` CIDR `block`, `rules`, and `unblock`.
- **Windows Server 2022 (`10.0.20348`, `wfp+windivert`):** Live Crucible confirmed `port_scan` slow-scan auto-ban (`12` ports @ `0.5s`), `icmp_flood` (`500 pps`), `udp_flood` (`1000 pps`), `/24` CIDR block with `/32` WFP allowlist precedence (`100%` attacker drop, `0%` allowlisted host loss), and `rules.json` persistence across daemon restart.
