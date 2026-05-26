# Port Scanner

TCP port reachability scanner with preset ranges, concurrency control, and CSV export.

---

## What it does

Attempts TCP connections to a range of ports on the target host using Swift's `Network.framework`. Results show open/closed/filtered status for each port.

---

## Interface

| Element | Description |
|---------|-------------|
| Host field | Hostname or IP to scan. Press Return to start. |
| Port range | Preset dropdown (Common, Well-known, All) or custom `start–end` |
| Concurrency | Simultaneous TCP probes (default: 50, max: 200) |
| Timeout | Per-port connection timeout in seconds (default: 1.5 s) |
| Progress | Live scan progress bar |
| Export (↑) | Save results as CSV |

---

## Port Range Presets

| Preset | Range | Count |
|--------|-------|-------|
| Common | 21, 22, 23, 25, 53, 80, 110, 143, 443, 445, 3306, 3389, 5432, 8080, 8443 | 15 ports |
| Well-known | 1–1023 | 1023 ports |
| All | 1–65535 | 65535 ports |
| Custom | User-defined | Variable |

---

## Result Table

| Column | Content |
|--------|---------|
| Port | Port number |
| Service | Common service name (SSH, HTTP, HTTPS, etc.) |
| Status | Open (green) / Closed (gray) / Filtered (orange) |
| Latency | TCP connect time in ms (open ports only) |

---

## Tips

- Start with **Common** preset for a quick reachability check
- Increase concurrency for faster full scans; decrease it if the target rate-limits connections
- Filtered means TCP RST was not received — the port may be firewalled
- Use with [Traceroute](Tool:-Traceroute) to confirm traffic reaches the target before scanning
- CSV export is useful for documenting firewall audit results
