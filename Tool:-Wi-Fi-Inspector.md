# Wi-Fi Inspector

Detailed WLAN information — SSID, BSSID, channel, security, RSSI, SNR, transmit rate, and signal history sparkline.

---

## What it does

Queries `CoreWLAN` for the current Wi-Fi association state and displays detailed radio and security information. Updates every 2 seconds.

---

## Displayed Information

| Field | Description |
|-------|-------------|
| SSID | Network name |
| BSSID | Access point MAC address |
| Channel | Wi-Fi channel number and band (2.4 GHz / 5 GHz / 6 GHz) |
| Security | WPA2-Personal, WPA3, WEP, Open, etc. |
| RSSI | Received Signal Strength Indicator in dBm |
| Noise | Noise floor in dBm |
| SNR | Signal-to-Noise Ratio in dB (RSSI − Noise) |
| Tx Rate | Current transmit rate in Mbps |
| Country | Regulatory country code |

---

## Signal Strength Indicators

### RSSI Levels

| RSSI | Quality | Icon |
|------|---------|------|
| ≥ −50 dBm | Excellent | Wi-Fi bars (full) |
| −50 to −70 dBm | Good to fair | Wi-Fi bars (partial) |
| < −70 dBm | Poor | Wi-Fi with exclamation |
| Disconnected | No signal | Wi-Fi slash |

### SNR Color Coding

| SNR | Color |
|-----|-------|
| ≥ 25 dB | Green — good |
| 15–24 dB | Orange — marginal |
| < 15 dB | Red — poor |

---

## RSSI History Sparkline

A rolling canvas chart of the last 30 RSSI samples (sampled every 2 s = 60-second window). Shows signal stability over time — a flat line at a good level means solid coverage; spikes downward indicate interference or AP handoff events.

---

## Tips

- SNR is more meaningful than RSSI alone — low noise floor means even a weak signal performs well
- BSSID shows which AP you're connected to; useful when multiple APs share the same SSID (mesh networks)
- Transmit rate drops well below theoretical maximum often indicates distance, interference, or mismatched capabilities
- SNR < 15 dB typically causes visible performance degradation and retransmissions
- Use with [Ping](Tool:-Ping) to correlate RSSI drops with latency spikes
