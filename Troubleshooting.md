# Troubleshooting

Common issues and solutions for LibDC-Swift.

## Connection Issues

### Device Not Discovered

**Problem**: Device doesn't appear in scan results

**Solutions**:
1. **Enable Bluetooth** on your device
2. **Put dive computer in BLE mode**
   - Shearwater: Menu → Dive Setup → BLE → Enable
3. **Check distance** - Keep devices within 3 meters
4. **Restart Bluetooth** - Toggle Bluetooth off/on
5. **Restart dive computer** - Power cycle the device

### Connection Fails

**Problem**: Connection attempt fails or times out

**Solutions**:
1. **Verify device is not connected** to another app
2. **Check pairing** - Remove from system Bluetooth settings
3. **Clear app data** - Delete and reinstall app
4. **Update firmware** - Ensure dive computer has latest firmware

## Download Issues

### DC_STATUS_PROTOCOL Error

**Problem**: Download starts but fails with protocol error

**Cause**: BLE packet boundary issues (fixed in latest version)

**Solutions**:
1. **Update to latest version** - Contains packet boundary fix
2. **Check firmware** - Ensure dive computer firmware is current
3. **Retry download** - Temporary BLE interference

### Download Stops After First Block

**Problem**: Only first packet downloaded, then stops

**Cause**: Fixed in v1.0.0+ (BLE read concatenation issue)

**Solution**: Update to latest version with per-packet reading

### No New Dives Downloaded

**Problem**: Says "No new dives" but you have new dives

**Solutions**:
1. **Check fingerprint** - May be detecting old dives as "downloaded"
2. **Reset fingerprint** - Clear stored fingerprints in settings
3. **Force full download** - Disable fingerprinting temporarily
4. **Verify dive computer** - Check dives exist on device

### Fingerprint Not Working

**Problem**: Downloads all dives every time

**Cause**: Fingerprinting was disabled for debugging

**Solution**: Ensure you're using v1.0.0+ with fingerprinting re-enabled

## Data Issues

### Missing Dive Events

**Problem**: Can't see gas changes, bookmarks, etc.

**Cause**: Events are parsed but not displayed in UI

**Solution**: Events are in `DiveProfilePoint.events[]` - implement UI display

### Wrong Average Depth

**Problem**: Average depth seems incorrect

**Explanation**: We use time-weighted averaging (trapezoidal rule), which is more accurate than arithmetic mean. This accounts for time spent at each depth.

### Missing Temperature/Pressure Data

**Problem**: Some fields show nil or 0

**Causes**:
1. **Dive computer doesn't record** that field
2. **Sensor malfunction** during dive
3. **Manufacturer limitation** - Not all devices track all data

**Solution**: Check device capabilities in manual

## BLE Issues

### Slow Download Speed

**Problem**: Downloads taking very long

**Solutions**:
1. **Reduce distance** - Move devices closer
2. **Remove interference** - Turn off other Bluetooth devices
3. **Check battery** - Low battery affects BLE performance
4. **Restart both devices** - Clear BLE stack issues

### Disconnects During Download

**Problem**: Connection drops mid-download

**Solutions**:
1. **Stay in range** - Don't move devices apart
2. **Keep app active** - Don't let iOS put app to sleep
3. **Check battery** - Charge both devices
4. **Disable auto-lock** - Prevent device from sleeping

## Build Issues

### Module Not Found

**Problem**: `import LibDCSwift` fails

**Solution**:
```swift
// Ensure package is added correctly
dependencies: [
    .package(url: "https://github.com/deepsealabs/libdc-swift.git", from: "1.0.0")
]
```

### Linker Errors

**Problem**: libdivecomputer C library linking fails

**Solution**: Clean build folder (⇧⌘K) and rebuild

## Getting Help

Still having issues?

1. **Check Logs** - Enable debug logging for detailed output
2. **GitHub Issues** - Search existing issues or create new one
3. **Provide Details**:
   - Device model and firmware version
   - macOS/iOS version
   - LibDC-Swift version
   - Full error message
   - Steps to reproduce

## Debug Logging

Enable detailed logging:

```swift
Logger.shared.shouldShowRawData = true
```

This shows:
- BLE packet contents
- SLIP frame processing
- Parser operations
- Fingerprint matching
