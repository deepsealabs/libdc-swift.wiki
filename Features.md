# Features

Complete overview of LibDC-Swift capabilities.

## Core Features

### BLE Communication
- **Wireless connectivity** to BLE-enabled dive computers
- **Packet boundary preservation** for proper SLIP framing
- **Multi-manufacturer support** via libdivecomputer
- **Automatic service discovery** and characteristic negotiation
- **Connection management** with reconnection support

### Dive Data Extraction

#### Profile Data
- Time-series depth measurements
- **Time-weighted average depth** calculation
- Temperature profile (min/max/surface)
- Tank pressure readings
- Sensor data (PPO2, CNS, heart rate, bearing)

#### Metadata
- Dive date/time
- Max depth and duration
- Gas mixes used
- Tank information (volume, pressures)
- Dive mode (OC/CCR/SCR/Gauge/Freedive)
- Decompression model (Bühlmann GF, VPM, etc.)

#### Environmental Data
- Water salinity (fresh/salt)
- Atmospheric pressure
- GPS location (latitude/longitude/altitude)

#### Events
- Bookmarks/markers
- Gas changes
- Deco stops
- Ascent warnings
- Ceiling violations
- Safety stops

### Smart Downloads

#### Fingerprinting
- **Incremental downloads** - Only fetch new dives
- **Persistent storage** - Remember last download per device
- **Device-specific** - Tracked by model + serial number
- **Automatic updates** - Fingerprint saved after successful download

```swift
// Automatically handled - no new dives downloaded twice
viewModel.getFingerprint(forDeviceType: "Peregrine TX", serial: "12345")
```

### Progress Tracking

#### Live Activities (iOS 16.1+)
- Real-time download progress on Dynamic Island/Lock Screen
- Shows current dive number and total
- Automatic cleanup on completion/cancellation

#### Callbacks
```swift
onProgress: { current, total in
    // Update UI every 100ms (throttled)
}
```

## Supported Data Fields

### DC_FIELD Types (All Handled)
- `DIVETIME` - Total dive duration
- `MAXDEPTH` - Maximum depth reached
- `AVGDEPTH` - Time-weighted average (calculated)
- `TEMPERATURE_MINIMUM/MAXIMUM/SURFACE` - Temperature data
- `ATMOSPHERIC` - Surface pressure
- `SALINITY` - Water type
- `GASMIX_COUNT` / `GASMIX` - Gas mix information
- `TANK_COUNT` / `TANK` - Tank details
- `DIVEMODE` - Dive mode
- `DECOMODEL` - Deco algorithm
- `LOCATION` - GPS coordinates

### DC_SAMPLE Types (13/14 Handled)
- `TIME` - Timestamp
- `DEPTH` - Depth measurement
- `PRESSURE` - Tank pressure
- `TEMPERATURE` - Water temperature
- `EVENT` - Bookmarks and events
- `GASMIX` - Gas change
- `DECO` - Deco info (stops, NDL, TTS)
- `SETPOINT` - CCR setpoint
- `PPO2` - Partial pressure O2
- `CNS` - CNS oxygen tracking
- `RBT` - Remaining bottom time
- `HEARTBEAT` - Heart rate
- `BEARING` - Compass heading
- `VENDOR` - (Not handled - device-specific)

## Platform Support

### iOS
- BLE connectivity
- Live Activities
- Background downloads
- Device storage

### macOS
- BLE connectivity
- Device storage
- Full feature parity

### visionOS
- BLE connectivity (where supported)
- Spatial computing features ready

## Performance

### Optimization
- **Packet-based reading** - Preserves BLE boundaries
- **Throttled updates** - UI updates every 100ms max
- **Memory efficient** - Streaming data processing
- **Background support** - Continue downloads in background

### Typical Performance
- Shearwater Peregrine TX: ~2-3 seconds per dive
- 100 dives: ~3-5 minutes total
- Fingerprint check: Instant (stops at last downloaded dive)
