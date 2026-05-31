# Architecture

NetUtil follows a clean MVVM structure with no third-party dependencies, optimized for Swift 6 and macOS 15+.

---

## Directory Structure

```
NetUtil/
├── NetUtilApp.swift         # App entry point, ToolStore injection
├── ContentView.swift        # NavigationSplitView sidebar + detail router
│
├── Models/                  # Plain data types and service helpers
│   ├── BandwidthMonitor.swift   # Real-time traffic sampler
│   ├── CertInfo.swift           # SSL certificate chain model
│   ├── DNSRecord.swift          # DNS record types
│   ├── Exporter.swift           # PDF/CSV export engine
│   ├── HostHistory.swift        # Shared recent-host list (UserDefaults)
│   ├── NetworkInterface.swift   # getifaddrs() wrapper
│   ├── PingResult.swift         # PingStats and identifiable log lines
│   ├── PortResult.swift         # PortResult + service lookup table
│   ├── SpeedTestEngine.swift    # Parallel chunk download/upload logic
│   ├── SystemMonitor.swift      # CPU/RAM gauge data source
│   ├── ToolStore.swift          # App-level VM container (@Observable)
│   └── TracerouteHop.swift      # Hop model with optional GeoInfo
│
├── ViewModels/              # @MainActor @Observable classes
│   ├── DNSViewModel.swift       # Dig process wrapper
│   ├── HTTPLatencyViewModel.swift # URLSessionTaskMetrics integration
│   ├── MultiPingViewModel.swift  # Concurrent PingSlot management
│   ├── PortScanViewModel.swift   # withTaskGroup TCP probes
│   ├── SSLInspectorViewModel.swift # SecTrust chain extraction
│   └── TracerouteViewModel.swift # /usr/sbin/traceroute + geo lookup
│
├── Views/                   # SwiftUI views (Symmetrical layout)
│   ├── DashboardView.swift      # Mission Dashboard
│   ├── SettingsView.swift       # Tab-based settings router
│   ├── ...                      # Individual tool views
│   │
│   ├── Components/              # Reusable modular subviews
│   │   ├── StatCard.swift           # Standardized data cards
│   │   ├── MultiPingSlotRow.swift   # Extracted row component
│   │   └── ...                      # 10+ shared components
│   │
│   └── Settings/                # Fragmented settings panes
│       ├── GeneralPane.swift
│       ├── ThresholdsPane.swift
│       └── ...
│
└── NetUtilTests/            # Native Xcode Unit Test Suite
```

---

## Key Design Decisions

### 1. ToolStore — Process Persistence

`ToolStore` is a `@MainActor @Observable` singleton (via `@Environment`) instantiated at app startup. It owns all ViewModels, ensuring background tasks (like a long-running Ping) continue even when the user navigates to a different tool.

### 2. Observation Framework (Swift 6)

NetUtil migrated from `ObservableObject` to the modern `@Observable` framework. This provides more granular UI updates and eliminates redundant re-renders.

### 3. Strict MainActor Isolation

All ViewModels and Model samplers are isolated to the `@MainActor`. Background work is handled via:
- `Task.detached` or `nonisolated` static methods for parsing and I/O.
- `withTaskGroup` for structured parallel operations (Port Scanner, Speed Test).
- `readabilityHandler` callbacks that safely hop back to the Main Actor for state updates.

### 4. GPU-Accelerated UI

Real-time data visualization is a core feature. All Swift Charts and Canvas-based sparklines utilize the `.drawingGroup()` modifier to offload rendering to the GPU, keeping the Main Thread responsive during high-frequency monitoring.

### 5. Accessibility Inclusivity

NetUtil is fully audited for VoiceOver. Key patterns include:
- `.accessibilityElement(children: .combine)` on data cards to read titles and values together.
- `.accessibilityValue()` for dynamic units (ms, Mbps).
- Descriptive labels for all icon-only control buttons.

### 6. Process + Pipe for CLI Wrapper

Ping, Traceroute, and DNS tools wrap native macOS CLI binaries. Output is captured via `Pipe` and streamed in real-time, allowing results to appear incrementally without blocking.

---

## Data Flow

```
User Input (View)
    │
    ▼
ViewModel (@MainActor)
    │ spawns
    ▼
Background Operation (Process / TaskGroup / URLSession)
    │ async results
    ▼
State Update (@Observable)
    │ triggers
    ▼
GPU-Accelerated Re-render (View)
```
