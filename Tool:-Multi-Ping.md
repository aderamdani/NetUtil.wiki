# Multi-Ping

Simultaneous ping sessions to multiple hosts — live sparklines, loss%, avg RTT per host.

---

## What it does

Runs independent concurrent ping processes to any number of hosts at once. Each host gets its own row with a live sparkline, RTT stats, and loss indicator.

---

## Interface

| Element | Description |
|---------|-------------|
| Host field | Add a new host/IP. Press Return or click Add. |
| History menu | Clock icon shows recently used hosts |
| Start All / Stop All | Start or stop all running ping sessions |
| Remove (×) | Remove a host row and stop its ping |

---

## Row Columns

| Column | Description |
|--------|-------------|
| Status dot | Green = alive, orange = some loss, red = ≥50% loss |
| Host | Hostname or IP |
| Snt | Packets sent |
| Loss% | Packet loss percentage |
| Last (ms) | Most recent RTT |
| Avg (ms) | Running average RTT |
| Graph | Sparkline of last 60 samples (bars, color-coded) |

---

## Color Coding

Row background and status dot follow loss thresholds:
- **Green** — 0% loss
- **Orange** — 1–49% loss
- **Red** — ≥50% loss

RTT values (Last/Avg/sparkline bars) follow the same RTT thresholds as [Ping](Tool:-Ping).

---

## Tips

- Great for monitoring a group of servers or routers simultaneously
- Add gateway, DNS server, and a remote endpoint to spot where loss originates
- Hosts persist across sidebar navigation — pings keep running when you switch to another tool
- Sparkline bars turn red for timed-out packets
- Thresholds are shared with Ping — configure them in Settings
