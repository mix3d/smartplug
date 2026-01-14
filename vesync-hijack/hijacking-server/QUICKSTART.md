# Quick Start Guide

## Simplest Usage

### Local (macOS - Auto-detects WiFi)
```bash
npm install
node ./index.js -p your-wifi-password
```

### Docker (Environment Variable)
```bash
docker run --network host -e VESYNC_PASSWORD=your-password vesync-hijack
```

### Docker Compose (Recommended)
```bash
# 1. Set password
export VESYNC_PASSWORD=your-password

# 2. Run
docker-compose up -d
```

## Common Scenarios

### Scenario 1: First Time - Discover New Devices
```bash
# Start server
node ./index.js -p your-password

# Put devices in pairing mode
# Wait for automatic connection and upgrade
```

### Scenario 2: Use Custom Firmware
```bash
# Local
node ./index.js -p your-password -f ./firmware

# Docker
docker run --network host \
  -v ./firmware:/app/firmware:ro \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack -f /app/firmware
```

### Scenario 3: Connect to Known Device
```bash
node ./index.js -p your-password -d 192.168.1.100
```

## Options Cheat Sheet

| Option | What It Does | When Needed |
|--------|-------------|-------------|
| `-p` | WiFi password | **Always required** |
| `-s` | WiFi SSID | Only if auto-detect fails |
| `-b` | WiFi BSSID | Only if auto-detect fails |
| `-i` | Your IP address | Only if auto-detect fails |
| `-d` | Device IP | To connect to specific device |
| `-f` | Firmware path | To use custom firmware |

## Environment Variables

Instead of command-line, use environment variables:

```bash
export VESYNC_PASSWORD=your-password
export VESYNC_FIRMWARE_PATH=/app/firmware
node ./index.js
```

## Need More Help?

- See [USAGE.md](USAGE.md) for detailed explanations
- Run `node ./index.js --help` for command help
- Check [docker-compose.example.yml](docker-compose.example.yml) for Docker setup
