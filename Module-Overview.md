# Module Overview

CryWireless V2 consists of 5 core modules plus optional LCD support.

## Core Modules

### WiFi Attack Module
**Purpose**: WiFi network penetration testing

**Features**:
- Dual-band scanning (2.4GHz + 5GHz)
- Monitor mode automation
- Multiple attack types
- Real-time network discovery

---

### BLE Attack Module
**Purpose**: Bluetooth Low Energy spam attacks

**Features**:
- SourApple (iOS)
- Samsung BLE
- Google Fast Pair
- SwiftPair (Windows)

---

### Bluetooth Scanner
**Purpose**: Device discovery and reconnaissance

**Features**:
- Classic Bluetooth scanning
- BLE device scanning
- Dual-mode detection
- Real-time updates

---

### Handshake Capture
**Purpose**: WPA/WPA2 handshake capture

**Features**:
- Automated deauth + capture
- Hashcat format conversion
- 4-way handshake verification
- File export

---

### IR Explorer
**Purpose**: Infrared signal transmission

**Features**:
- IR database browser
- Serial transmission
- Batch execution
- Flipper Zero format support

---

### LCD Display (Optional)
**Purpose**: Real-time status display

**Features**:
- 16x2 I2C LCD support
- Attack progress
- Status messages
- Error notifications

## Module Comparison

| Module | Requires Hardware | Network Access | Difficulty |
|--------|------------------|----------------|------------|
| WiFi Attack | Monitor mode adapter | No | Medium |
| BLE Attack | ESP32/UART device | No | Easy |
| Bluetooth Scanner | Built-in BT | No | Easy |
| Handshake Capture | Monitor mode adapter | No | Medium |
| IR Explorer | IR transmitter | No | Easy |
| LCD Display | I2C LCD | No | Easy |

