# Traceroute

Hop-by-hop path discovery with RTT per probe and optional IP geolocation.

---

## What it does

Runs `/usr/sbin/traceroute` against the target and displays each intermediate hop with its IP address, hostname (if resolvable), round-trip time, and optionally country + city from ipinfo.io.

---

## Interface

| Element | Description |
|---------|-------------|
| Host field | Hostname, domain, or IP. Press Return to start. |
| Max Hops | Maximum TTL value (default: 30, configurable in Settings) |
| Geo toggle | Enable/disable ipinfo.io geolocation lookups |
| Path summary | Strip below the control bar showing hop count, last host, last RTT, avg path loss |
| Hop table | Columns: #, IP, Hostname, RTT (ms), Location |

---

## Path Summary Strip

Appears while traceroute is running and after completion:

- **Hops**: total responding hops
- **Last host**: hostname or IP of the final responding hop
- **Last RTT**: RTT of the final hop, color-coded by threshold
- **Avg loss**: percentage of hops that returned `* * *` (no response)

---

## Hop Table

| Column | Content |
|--------|---------|
| # | TTL / hop number |
| IP | Responding router IP |
| Host | Reverse-DNS name (if resolved) |
| RTT | Round-trip time in ms (color-coded) |
| Location | Country + city from ipinfo.io (when geo is enabled) |

Hops that don't respond show `* * *` in gray.

---

## Tips

- Disable geolocation if tracing frequently or on a slow connection — each hop triggers a separate API call
- `* * *` hops usually mean the router drops ICMP TTL-exceeded packets but still forwards traffic
- High RTT appearing suddenly at one hop and staying high indicates the bottleneck is at or before that hop
- Use **Traceroute + Ping** together: Ping tells you the endpoint latency, Traceroute shows where latency is added
