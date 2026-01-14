# Vesync Hijacking Server

Etekcity/Vesync smart plug firmware hijacking server.

## Features

- Periodically sends out AirKiss packets to have smart plugs join your WiFi
- Listens for UDP announcements from joined plugs
- Initiates TCP connections with joined plugs, instructs them to use the web server
- Accepts WebSocket requests from newly configured plugs, initiates firmware upgrade
- Serves up bootstrap firmware images (user1.bin/user2.bin)
- Serves up final complete image (firmware.bin)

## Prerequisites

- Node.js 18+ (for local development)
- Docker and Docker Compose (for containerized deployment)

## Quick Start

### Simplest Usage

```bash
# Local (macOS auto-detects WiFi)
npm install
node ./index.js -p your-wifi-password

# Docker
docker run --network host -e VESYNC_PASSWORD=your-wifi-password vesync-hijack
```

## Documentation

- **[SIMPLE_GUIDE.md](SIMPLE_GUIDE.md)** - ⭐ **Start here!** One-step hijacking guide - complete automated process
- **[QUICKSTART.md](QUICKSTART.md)** - Quick reference for common scenarios
- **[USAGE.md](USAGE.md)** - Comprehensive guide with all options explained, workflows, and examples
- **[docker-compose.example.yml](docker-compose.example.yml)** - Example Docker Compose configuration

Run `node ./index.js --help` for built-in help with examples.

## Key Feature: Fully Automated Process

The server handles the **complete hijacking process automatically** in a single run:
- ✅ Device discovery via AirKiss
- ✅ Automatic configuration
- ✅ Bootstrap firmware download
- ✅ Final firmware download
- ✅ Device reboot

**No restarts needed!** See [SIMPLE_GUIDE.md](SIMPLE_GUIDE.md) for details.

## Command Line Options

Run `node ./index.js --help` for detailed help, or see [USAGE.md](USAGE.md) for full documentation.

**Quick Reference:**
- `-p, --password <value>` - **REQUIRED** - WiFi password
- `-s, --ssid <value>` - WiFi SSID (auto-detected on macOS)
- `-b, --bssid <value>` - WiFi BSSID/MAC address (auto-detected on macOS)
- `-i, --ip <value>` - Local IP address (auto-detected)
- `-d, --device <value>` - Connect directly to specific device IP
- `-f, --firmware-path <value>` - Custom firmware directory path

**Environment Variables:** All options can be set via environment variables (e.g., `VESYNC_PASSWORD`, `VESYNC_SSID`, etc.)

## Docker Deployment

### Build the image

```bash
docker build -t vesync-hijack .
```

### Run with Docker

```bash
# Using host network mode (Linux) - recommended for UDP multicast
docker run --network host vesync-hijack -p <wifi_password>

# Using bridge mode with port mappings (Windows/Mac)
docker run -p 18266:18266/udp -p 17273:17273/tcp -p 41234:41234/tcp vesync-hijack -p <wifi_password>

# With custom firmware directory (mount your firmware files)
docker run --network host -v /path/to/your/firmware:/app/firmware:ro vesync-hijack -p <password> -f /app/firmware

# With additional options and custom firmware
docker run --network host -v /path/to/your/firmware:/app/firmware:ro vesync-hijack -p <password> -s <ssid> -b <bssid> -i <ip> -f /app/firmware

# Connect directly to a device with custom firmware
docker run --network host -v /path/to/your/firmware:/app/firmware:ro vesync-hijack -d <device_ip> -p <password> -f /app/firmware
```

**Note:** The firmware directory should contain:
- `user1.bin` - Bootstrap firmware image 1
- `user2.bin` - Bootstrap firmware image 2  
- `firmware.bin` - Final complete firmware image

### Using Docker Compose

**Option 1: Environment Variables (Recommended)**
```bash
# Set environment variable
export VESYNC_PASSWORD=your-password

# Or create .env file
echo "VESYNC_PASSWORD=your-password" > .env

# Run
docker-compose up -d
```

**Option 2: Command Line**
```bash
# Edit docker-compose.yml and uncomment/modify the command line
docker-compose up -d
```

**See [docker-compose.example.yml](docker-compose.example.yml) for a complete example.**

**Note:** 
- Host network mode is recommended for proper UDP multicast functionality. On Windows/Mac, you may need to use bridge mode with port mappings.
- When using custom firmware, ensure your firmware directory contains `user1.bin`, `user2.bin`, and `firmware.bin` files.

## Custom Firmware Files

The server can serve custom firmware files from a specified directory. Place your firmware files in a directory with the following files:

- `user1.bin` - Bootstrap firmware image 1
- `user2.bin` - Bootstrap firmware image 2
- `firmware.bin` - Final complete firmware image

### Using Custom Firmware Locally

```bash
# Point to your firmware directory
node ./index.js -p <wifi_password> -f /path/to/firmware/directory
```

### Using Custom Firmware with Docker

```bash
# Mount your firmware directory as a volume
docker run --network host \
  -v /path/to/your/firmware:/app/firmware:ro \
  vesync-hijack \
  -p <wifi_password> \
  -f /app/firmware
```

### Example Directory Structure

```
/path/to/firmware/
├── user1.bin
├── user2.bin
└── firmware.bin
```

## Ports

- **18266/udp** - UDP port for device announcements
- **17273/tcp** - HTTP port for web server and firmware downloads
- **41234/tcp** - TCP port for device configuration

## License

MIT License
