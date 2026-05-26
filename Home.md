# NetUtil Wiki

**NetUtil** is a native macOS network diagnostics toolkit with 12 tools — all built with SwiftUI, zero third-party dependencies.

---

## Navigation

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Requirements, install, first launch |
| [Tools Overview](Tools-Overview) | All 12 tools at a glance |
| [Ping](Tool:-Ping) | ICMP latency monitor |
| [Traceroute](Tool:-Traceroute) | Hop-by-hop path discovery |
| [Multi-Ping](Tool:-Multi-Ping) | Simultaneous multi-host ping |
| [Port Scanner](Tool:-Port-Scanner) | TCP port reachability |
| [HTTP Latency](Tool:-HTTP-Latency) | Full request waterfall timing |
| [DNS Lookup](Tool:-DNS-Lookup) | DNS record queries |
| [WHOIS](Tool:-WHOIS) | Domain/IP registration info |
| [SSL/TLS Inspector](Tool:-SSL-TLS-Inspector) | Certificate chain inspection |
| [Network Interfaces](Tool:-Network-Interfaces) | Interface info and status |
| [Wi-Fi Inspector](Tool:-Wi-Fi-Inspector) | WLAN signal and channel details |
| [Route Table](Tool:-Route-Table) | IPv4/IPv6 routing table |
| [Bandwidth Monitor](Tool:-Bandwidth-Monitor) | Per-interface RX/TX rate |
| [Settings](Settings) | All configurable options |
| [Architecture](Architecture) | Code structure and design decisions |
| [Building from Source](Building-from-Source) | Xcode build instructions |

---

## Quick Start

```bash
git clone https://github.com/aderamdani/NetUtil.git
cd NetUtil
open NetUtil.xcodeproj
```

Set your Team in **Signing & Capabilities**, then press **⌘R**.

---

## Download

Get the latest release: [NetUtil Releases](https://github.com/aderamdani/NetUtil/releases/latest)
