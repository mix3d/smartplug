# Simple One-Step Hijacking Guide

## Overview

The hijacking server now handles the **complete upgrade process automatically** in a single run. No restarts needed!

## Complete Automated Flow

The server automatically handles all these steps:

1. ✅ **Broadcasts AirKiss packets** - Devices in pairing mode will discover your WiFi
2. ✅ **Listens for device announcements** - Devices broadcast when they join your network
3. ✅ **Connects to devices** - Server automatically establishes TCP connection
4. ✅ **Configures devices** - Tells devices to use our web server
5. ✅ **Accepts WebSocket connections** - Devices connect for upgrade instructions
6. ✅ **Initiates firmware upgrade** - Server sends upgrade command
7. ✅ **Serves bootstrap firmware** - Devices download `user1.bin` or `user2.bin`
8. ✅ **Serves final firmware** - Bootstrap firmware downloads `firmware.bin`
9. ✅ **Device reboots** - With your custom firmware installed

**All of this happens automatically - just start the server once!**

## Quick Start

### Step 1: Prepare Firmware Files

Place your firmware files in a directory:
```
firmware/
├── user1.bin    # Bootstrap firmware for partition 1
├── user2.bin    # Bootstrap firmware for partition 2
└── firmware.bin # Your final custom firmware
```

### Step 2: Start the Server

```bash
# Local
node ./index.js -p your-wifi-password -f ./firmware

# Docker
docker run --network host \
  -v ./firmware:/app/firmware:ro \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack -f /app/firmware
```

### Step 3: Put Device in Pairing Mode

1. **Hold the button** on your smart plug
2. **Wait for LED to turn solid blue** (Smart Config mode)
3. **Release the button**
4. **Wait** - The server will handle everything automatically!

## What You'll See

The server provides clear progress messages:

```
═══════════════════════════════════════════════════════════
  Vesync Hijack Server - Ready for Device Hijacking
═══════════════════════════════════════════════════════════

📡 Sending Smart Config packets...
👂 Listening for device announcements on UDP port 18266
🌐 Web server ready on port 17273

📋 Instructions:
   1. Put your smart plug into pairing mode (hold button until LED is solid blue)
   2. Wait for device to connect and upgrade automatically
   3. The process will complete without restarting the server

═══════════════════════════════════════════════════════════

🔔 Device discovered: 192.168.1.100
✅ Connected to device 192.168.1.100
   Configuring device to use our web server...

🔌 WebSocket connection established from 192.168.1.100
   Device is ready for firmware upgrade

🚀 Initiating firmware upgrade for device 192.168.1.100
   Upgrade URL: http://192.168.1.10:17273
   Waiting for device to request firmware files...

[HTTP] Serving upgrade request: /upgrade/user1.bin -> /user1.bin
[HTTP] Serving firmware file: user1.bin (123456 bytes)

[HTTP] Serving firmware file: firmware.bin (456789 bytes)
```

## No Restarts Needed!

The server handles:
- ✅ Initial device discovery and configuration
- ✅ Bootstrap firmware download (`user1.bin` or `user2.bin`)
- ✅ Final firmware download (`firmware.bin`)
- ✅ Device reboot and verification

Everything happens in **one continuous session**.

## Troubleshooting

### Device Not Discovered
- Ensure device is in Smart Config mode (solid blue LED)
- Check that server and device are on the same network
- Verify WiFi password is correct

### Firmware Files Not Found
- Check that all three files exist: `user1.bin`, `user2.bin`, `firmware.bin`
- Verify the firmware path is correct
- Check file permissions

### Upgrade Stuck
- Device may need to reboot - wait a few minutes
- Check server logs for error messages
- Try putting device back into pairing mode

## Advanced: Direct Device Connection

If you know the device IP address:

```bash
node ./index.js -p your-password -d 192.168.1.100 -f ./firmware
```

This skips the discovery phase and connects directly to the device.

## Summary

**One server start = Complete hijacking process**

No manual steps, no restarts, no complexity. Just:
1. Start server with firmware path
2. Put device in pairing mode
3. Wait for automatic completion

That's it! 🎉
