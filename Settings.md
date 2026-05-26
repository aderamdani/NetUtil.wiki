# Settings

All NetUtil settings persist via `@AppStorage` (UserDefaults). Open Settings with **⌘,**.

---

## Ping & Multi-Ping

| Setting | Default | Description |
|---------|---------|-------------|
| Ping count | 100 | Packets sent per run (`-c` flag) |
| Ping interval | 0.5 s | Delay between packets (`-i` flag) |
| RTT warn threshold | 20 ms | RTT below this → green |
| RTT critical threshold | 100 ms | RTT above this → red |
| Loss alert threshold | 5% | Loss% above this → highlighted red |

RTT thresholds apply to Ping, Multi-Ping sparklines, and Traceroute RTT values.

---

## Traceroute

| Setting | Default | Description |
|---------|---------|-------------|
| Max hops | 30 | Maximum TTL (`traceroute -m`) |
| Geolocation | On | Enable ipinfo.io country/city lookups per hop |

---

## Port Scanner

| Setting | Default | Description |
|---------|---------|-------------|
| Concurrency | 50 | Simultaneous TCP probes |
| Timeout | 1.5 s | Per-port TCP connect timeout |

Higher concurrency = faster scans but more aggressive on the target.

---

## HTTP Latency

| Setting | Default | Description |
|---------|---------|-------------|
| Request timeout | 15 s | URLSession task timeout |

---

## SSL/TLS Inspector

| Setting | Default | Description |
|---------|---------|-------------|
| Connection timeout | 10 s | TLS handshake timeout |

---

## Menu Bar

| Setting | Default | Description |
|---------|---------|-------------|
| Monitor host | `8.8.8.8` | Host to ping in menu bar indicator |

---

## Resetting Settings

All settings are stored in `UserDefaults` under the app bundle identifier. To reset to defaults:

```bash
defaults delete com.aderamdani.NetUtil
```

Or delete preferences via **~/Library/Preferences/**.
