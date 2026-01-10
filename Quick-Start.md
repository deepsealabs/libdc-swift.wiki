# Quick Start

Get LibDC-Swift running in your project in 3 steps.

## Installation

### Swift Package Manager

Add to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/deepsealabs/libdc-swift.git", from: "1.0.0")
]
```

Or in Xcode: **File → Add Package Dependencies** → Enter repository URL

## Basic Usage

### 1. Initialize BLE Manager

```swift
import LibDCSwift

let bleManager = CoreBluetoothManager.shared
bleManager.startScanning()
```

### 2. Connect to Device

```swift
// Connect using device UUID
let connected = DeviceConfiguration.openBLEDevice(
    name: "Shearwater Peregrine",
    deviceAddress: device.identifier.uuidString
)
```

### 3. Download Dive Logs

```swift
let viewModel = DiveDataViewModel()

DiveLogRetriever.retrieveDiveLogs(
    from: devicePtr,
    device: peripheral,
    viewModel: viewModel,
    bluetoothManager: bleManager,
    onProgress: { current, total in
        print("Downloaded \(current + 1) of \(total) dives")
    },
    completion: { success in
        if success {
            print("Downloaded \(viewModel.dives.count) dives")
        }
    }
)
```

## Accessing Dive Data

```swift
for dive in viewModel.dives {
    print("Dive #\(dive.number)")
    print("Max Depth: \(dive.maxDepth)m")
    print("Avg Depth: \(dive.avgDepth)m")
    print("Duration: \(dive.divetime)s")
    print("Temperature: \(dive.temperature)°C")

    // Access profile data
    for point in dive.profile {
        print("Time: \(point.time)s, Depth: \(point.depth)m")
    }
}
```

## Next Steps

- [Supported Devices](Supported-Devices) - Check device compatibility
- [Features](Features) - Explore all available features
- [Troubleshooting](Troubleshooting) - Fix common issues
