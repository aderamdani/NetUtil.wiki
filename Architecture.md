# Architecture

NetUtil follows a clean MVVM structure with no third-party dependencies.

---

## Directory Structure

```
NetUtil/
├── NetProbeApp.swift        # App entry point, ToolStore injection, window definitions
├── ContentView.swift        # NavigationSplitView sidebar + detail router
│
├── Models/                  # Plain data types and service helpers
│   ├── CertInfo.swift           # SSL certificate chain model (CertInfo, CertResult)
│   ├── DNSRecord.swift          # DNS record types
│   ├── Exporter.swift           # NSSavePanel helper for CSV/text export
│   ├── HTTPLatencyResult.swift  # HTTP phase timing model
│   ├── HostHistory.swift        # Shared recent-host list (UserDefaults, max 10)
│   ├── NetworkInterface.swift   # getifaddrs() wrapper
│   ├── PingResult.swift         # PingStats (min/avg/max/jitter/loss), PingSample
│   ├── PortResult.swift         # PortResult + service name lookup table
│   ├── RouteEntry.swift         # Routing table entry parser
│   ├── ToolStore.swift          # App-level VM container (ObservableObject)
│   └── TracerouteHop.swift      # Hop model with optional GeoInfo
│
├── ViewModels/              # @MainActor ObservableObject classes
│   ├── DNSViewModel.swift
│   ├── HTTPLatencyViewModel.swift   # URLSessionTaskMetrics delegate
│   ├── MultiPingViewModel.swift     # PingSlot array, concurrent ping tasks
│   ├── NetworkInterfaceViewModel.swift
│   ├── PingViewModel.swift          # Process + Pipe → /sbin/ping
│   ├── PortScanViewModel.swift      # withTaskGroup concurrent TCP probes
│   ├── SSLInspectorViewModel.swift  # SecTrust chain extraction
│   └── TracerouteViewModel.swift    # /usr/sbin/traceroute + geo lookup
│
└── Views/                   # SwiftUI views
    ├── AboutView.swift
    ├── BandwidthView.swift
    ├── DNSView.swift
    ├── HTTPLatencyView.swift
    ├── HelpView.swift
    ├── MenuBarView.swift
    ├── MultiPingView.swift
    ├── NetworkInterfaceView.swift
    ├── PingView.swift
    ├── PortScanView.swift
    ├── RouteTableView.swift
    ├── SSLInspectorView.swift
    ├── SettingsView.swift
    ├── TracerouteView.swift
    ├── WhoisView.swift
    └── WiFiInspectorView.swift
```

---

## Key Design Decisions

### 1. ToolStore — Process Persistence Across Navigation

`ToolStore` is a `@MainActor ObservableObject` instantiated at app startup in `NetProbeApp` via `@StateObject`. It owns all active-probing ViewModels as `let` properties.

```swift
@StateObject private var tools = ToolStore()
// ...
ContentView().environmentObject(tools)
```

Views receive VMs via `@ObservedObject` (not `@StateObject`) — they observe without owning. When the user navigates away, the view is destroyed but the VM and its running `Process` live on in `ToolStore`.

### 2. @MainActor Throughout

All ViewModels are `@MainActor`-isolated. Background work:
- `Process` + `Pipe` → output read on `readabilityHandler` (background queue), results dispatched back via `Task { @MainActor in ... }`
- `URLSession` delegate callbacks → `Task { @MainActor in ... }`
- `withTaskGroup` port scanning → results published from `@MainActor` function

### 3. Process + Pipe for CLI Tools

Ping, traceroute, dig, whois, and netstat are spawned as subprocesses. Output is read line-by-line via `fileHandleForReading.readabilityHandler` so the UI updates incrementally rather than waiting for the process to finish.

### 4. No .badge() on Tagged List Rows

On macOS, applying `.badge()` after `.tag()` on rows in `List(selection:)` breaks tag propagation — clicks stop registering. The sidebar uses plain `Label(...).tag($0)` with no badge modifier.

### 5. SecTrustCopyCertificateChain (macOS 12+)

Uses `SecTrustCopyCertificateChain` instead of the deprecated `SecTrustGetCertificateAtIndex` for certificate chain extraction.

### 6. getifaddrs() for Bandwidth

Polls `if_data.ifi_ibytes` / `ifi_obytes` each second and computes byte deltas. No `sudo` or elevated privileges required.

---

## Data Flow

```
User Input
    │
    ▼
View (SwiftUI)
    │ calls
    ▼
ViewModel (@MainActor ObservableObject)
    │ spawns
    ▼
Process / URLSession / Network.framework
    │ async result
    ▼
@Published properties → View re-renders
```
