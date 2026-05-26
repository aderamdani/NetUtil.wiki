# Route Table

IPv4 and IPv6 routing table from `netstat -rn` with flag descriptions and text filter.

---

## What it does

Runs `netstat -rn` and parses both IPv4 and IPv6 routing tables into a filterable, readable table with flag explanations.

---

## Interface

| Element | Description |
|---------|-------------|
| Filter field | Live text search across all columns |
| IPv4 / IPv6 toggle | Switch between address families |
| Refresh button | Re-read the routing table on demand |

---

## Table Columns

| Column | Content |
|--------|---------|
| Destination | Network or host address |
| Gateway | Next-hop router or interface |
| Flags | Route flags (see below) |
| Interface | Network interface used |
| Refs | Reference count |
| Use | Packet count |

---

## Route Flags

| Flag | Meaning |
|------|---------|
| U | Route is up |
| G | Route via a gateway (not directly connected) |
| H | Host route (specific host, not a network) |
| S | Static route (manually configured) |
| C | Route is a clone |
| W | Cloned from a host route |
| L | Link route (interface address) |
| I | Reject route (ICMP unreachable) |
| B | Blackhole route (silently drop packets) |

---

## Default Route

The default route (destination `default` or `0.0.0.0/0`) shows where traffic goes when no more specific route matches — typically your router's LAN IP.

---

## Tips

- Filter by interface name (e.g., `en0`) to see only routes on a specific interface
- Missing default route means no internet gateway — check DHCP
- Multiple routes to the same destination (different metrics) indicate multipath or VPN split-tunneling
- `lo0` routes for 127.0.0.1/8 and ::1 are always present and normal
- VPN connections typically add a new default route with lower metric than the existing one
