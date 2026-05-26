# Ping

ICMP echo latency monitor with live chart and full statistics.

---

## What it does

Sends ICMP echo requests to the target host via `/sbin/ping` and displays real-time RTT measurements, loss percentage, and a rolling chart.

---

## Interface

| Element | Description |
|---------|-------------|
| Host field | Enter hostname, domain, or IP address. Press Return to start. |
| Count | Number of pings to send (default: 100, configurable in Settings) |
| Interval | Delay between pings in seconds (default: 0.5 s) |
| Start/Stop | Starts a ping run; turns red as Cancel while running |
| Stats bar | Min / Avg / Max / Jitter / Loss — updates live |
| RTT chart | Rolling line chart of the last N samples, color-coded by threshold |

---

## Statistics

| Stat | Calculation |
|------|-------------|
| Min | Minimum RTT seen |
| Avg | Running mean |
| Max | Maximum RTT seen |
| Jitter | Standard deviation of RTT (incremental sum-of-squares method) |
| Loss% | `(transmitted - received) / transmitted × 100` |

---

## Color Coding

RTT values are colored by configurable thresholds (Settings → RTT thresholds):

- **Green** — below warn threshold (default: 20 ms)
- **Orange** — between warn and critical (default: 20–100 ms)
- **Red** — above critical threshold (default: 100 ms+)

Loss% turns red when it exceeds the loss alert threshold (default: 5%).

---

## Tips

- Ping to `8.8.8.8` for a baseline Google DNS latency check
- Use a low interval (0.1 s) for high-frequency sampling during network events
- The count field accepts up to 9999; set to 0 for unlimited (runs until stopped)
- Jitter > 5 ms on a wired connection usually indicates switch or ISP issues
