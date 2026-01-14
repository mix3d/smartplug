# Vesync Hijack Server - Usage Guide

## Quick Start

### Simplest Usage (macOS/Linux with auto-detection)

```bash
# Local
node ./index.js -p your-wifi-password

# Docker
docker run --network host -e VESYNC_PASSWORD=your-wifi-password vesync-hijack
```

## Command-Line Options Explained

### Required Options

#### `-p, --password <value>` (REQUIRED)
**What it does:** Sets the WiFi password that devices will use to connect to your network.

**When to use:** Always required. This is the password for the WiFi network you want the smart plugs to join.

**Example:**
```bash
-p MySecurePassword123
```

---

### Optional WiFi Configuration

These options help when auto-detection fails or you want to be explicit.

#### `-s, --ssid <value>`
**What it does:** Specifies the WiFi network name (SSID).

**When to use:**
- Auto-detection fails (non-macOS systems)
- You have multiple WiFi networks
- You want to be explicit about which network to use

**Auto-detection:** On macOS, this is automatically detected from your connected WiFi.

**Example:**
```bash
-s "My Home WiFi"
```

#### `-b, --bssid <value>`
**What it does:** Specifies the MAC address of your WiFi access point.

**When to use:**
- Auto-detection fails (non-macOS systems)
- You have multiple access points with the same SSID
- You want to target a specific access point

**Auto-detection:** On macOS, this is automatically detected.

**Format:** `00:11:22:33:44:55`

**Example:**
```bash
-b 00:11:22:33:44:55
```

#### `-i, --ip <value>`
**What it does:** Specifies your machine's IP address on the local network.

**When to use:**
- Auto-detection picks the wrong network interface
- You have multiple network interfaces
- You want to use a specific IP address

**Auto-detection:** Automatically finds the first non-internal IPv4 interface.

**Example:**
```bash
-i 192.168.1.10
```

---

### Device Connection Modes

#### `-d, --device <value>`
**What it does:** Connects directly to a specific device by IP address instead of broadcasting and waiting for devices.

**When to use:**
- You already know the device's IP address
- You want to upgrade a specific device
- You're troubleshooting and want to skip the discovery phase

**How it works:** Skips AirKiss broadcasting and UDP listening, goes straight to connecting to the specified device.

**Example:**
```bash
-d 192.168.1.100
```

**Without `-d`:** The server broadcasts AirKiss packets and listens for any devices that join your WiFi, then automatically connects to them.

---

### Firmware Configuration

#### `-f, --firmware-path <value>`
**What it does:** Specifies a directory containing custom firmware files to serve to devices.

**When to use:**
- You have custom firmware files (user1.bin, user2.bin, firmware.bin)
- You want to use firmware from a specific location
- You're mounting firmware files in Docker

**Default:** If not specified, uses `./assets` directory.

**Required files in directory:**
- `user1.bin` - Bootstrap firmware image 1
- `user2.bin` - Bootstrap firmware image 2
- `firmware.bin` - Final complete firmware image

**Example:**
```bash
-f /path/to/firmware
```

---

## Common Workflows

### Workflow 1: First-Time Setup (Discover and Upgrade Devices)

**Scenario:** You have new smart plugs that need to be hijacked.

```bash
# 1. Start the server (auto-detects WiFi on macOS)
node ./index.js -p your-wifi-password

# 2. Put your smart plugs into pairing mode
# 3. Wait for devices to connect and upgrade automatically
```

**What happens:**
1. Server broadcasts AirKiss packets
2. Devices join your WiFi
3. Devices announce themselves via UDP
4. Server connects to devices and configures them
5. Devices connect via WebSocket
6. Server initiates firmware upgrade
7. Devices download and install firmware

---

### Workflow 2: Using Custom Firmware

**Scenario:** You want to flash custom firmware to devices.

```bash
# Local
node ./index.js -p your-password -f ./my-firmware

# Docker
docker run --network host \
  -v /path/to/firmware:/app/firmware:ro \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack \
  -f /app/firmware
```

**What happens:**
- Server serves firmware files from your specified directory
- Devices download your custom firmware instead of default

---

### Workflow 3: Direct Device Connection

**Scenario:** You know the device IP and want to upgrade it directly.

```bash
node ./index.js -p your-password -d 192.168.1.100
```

**What happens:**
- Skips broadcasting and discovery
- Connects directly to the specified device
- Configures and upgrades that device only

---

### Workflow 4: Docker with Environment Variables

**Scenario:** You want a clean, configuration-based setup.

```bash
# Create .env file
cat > .env << EOF
VESYNC_PASSWORD=your-password
VESYNC_FIRMWARE_PATH=/app/firmware
EOF

# Use docker-compose
docker-compose up -d
```

**Benefits:**
- No passwords in command history
- Easy to version control (exclude .env from git)
- Cleaner docker-compose.yml

---

## Environment Variables

All command-line options can be set via environment variables:

| Option | Environment Variable | Required |
|--------|---------------------|----------|
| `-p, --password` | `VESYNC_PASSWORD` | Yes |
| `-s, --ssid` | `VESYNC_SSID` | No |
| `-b, --bssid` | `VESYNC_BSSID` | No |
| `-i, --ip` | `VESYNC_IP` | No |
| `-d, --device` | `VESYNC_DEVICE` | No |
| `-f, --firmware-path` | `VESYNC_FIRMWARE_PATH` | No |

**Priority:** Command-line arguments override environment variables.

---

## Docker Examples

### Basic Docker Run

```bash
# Using environment variable
docker run --network host \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack

# Using command line
docker run --network host \
  vesync-hijack \
  -p your-password
```

### With Custom Firmware

```bash
docker run --network host \
  -v /path/to/firmware:/app/firmware:ro \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack \
  -f /app/firmware
```

### Windows/Mac (Bridge Mode)

```bash
docker run \
  -p 18266:18266/udp \
  -p 17273:17273/tcp \
  -p 41234:41234/tcp \
  -e VESYNC_PASSWORD=your-password \
  vesync-hijack
```

### Docker Compose

```yaml
# docker-compose.yml
services:
  vesync-hijack:
    build: .
    network_mode: host
    environment:
      - VESYNC_PASSWORD=your-password
    volumes:
      - ./firmware:/app/firmware:ro
```

Then run:
```bash
docker-compose up -d
```

---

## Troubleshooting

### "Failed to find WiFi interface"
**Solution:** Specify WiFi details manually:
```bash
-s "YourWiFiName" -b "00:11:22:33:44:55" -i "192.168.1.10"
```

### "Failed to find our IP address"
**Solution:** Specify IP address:
```bash
-i 192.168.1.10
```

### Devices not connecting
**Check:**
1. WiFi password is correct
2. Devices are in pairing mode
3. Server is on the same network
4. Firewall isn't blocking ports (18266/udp, 17273/tcp, 41234/tcp)

### Firmware files not found
**Solution:** Verify firmware path and files exist:
```bash
ls -la /path/to/firmware/
# Should show: user1.bin, user2.bin, firmware.bin
```

---

## Port Reference

- **18266/udp** - Device announcements (devices broadcast here when they join)
- **17273/tcp** - HTTP server (firmware downloads)
- **41234/tcp** - Device configuration (server connects here to configure devices)

Make sure these ports are accessible on your network.
