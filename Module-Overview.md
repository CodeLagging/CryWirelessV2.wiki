# Module Overview

CryWireless V2 consists of 5 core modules plus optional LCD support.

## Core Modules

### 1️⃣ WiFi Attack Module
**Purpose**: WiFi network penetration testing

**Features**:
- Dual-band scanning (2.4GHz + 5GHz)
- Monitor mode automation
- Multiple attack types
- Real-time network discovery

**Learn More**: [[WiFi Attack Module]]

---

### 2️⃣ BLE Attack Module
**Purpose**: Bluetooth Low Energy spam attacks

**Features**:
- SourApple (iOS)
- Samsung BLE
- Google Fast Pair
- SwiftPair (Windows)

**Learn More**: [[BLE Attack Module]]

---

### 3️⃣ Bluetooth Scanner
**Purpose**: Device discovery and reconnaissance

**Features**:
- Classic Bluetooth scanning
- BLE device scanning
- Dual-mode detection
- Real-time updates

**Learn More**: [[Bluetooth Scanner Module]]

---

### 4️⃣ Handshake Capture
**Purpose**: WPA/WPA2 handshake capture

**Features**:
- Automated deauth + capture
- Hashcat format conversion
- 4-way handshake verification
- File export

**Learn More**: [[Handshake Capture Module]]

---

### 5️⃣ IR Explorer
**Purpose**: Infrared signal transmission

**Features**:
- IR database browser
- Serial transmission
- Batch execution
- Flipper Zero format support

**Learn More**: [[IR Explorer Module]]

---

### 📟 LCD Display (Optional)
**Purpose**: Real-time status display

**Features**:
- 16x2 I2C LCD support
- Attack progress
- Status messages
- Error notifications

**Learn More**: [[LCD Display Setup]]

## Module Comparison

| Module | Requires Hardware | Network Access | Difficulty |
|--------|------------------|----------------|------------|
| WiFi Attack | Monitor mode adapter | No | Medium |
| BLE Attack | ESP32/UART device | No | Easy |
| Bluetooth Scanner | Built-in BT | No | Easy |
| Handshake Capture | Monitor mode adapter | No | Medium |
| IR Explorer | IR transmitter | No | Easy |
| LCD Display | I2C LCD | No | Easy |

## Quick Module Selection Guide

**For WiFi Testing**: Use [[WiFi Attack Module]] or [[Handshake Capture Module]]

**For Bluetooth Testing**: Use [[Bluetooth Scanner Module]] or [[BLE Attack Module]]

**For IR/RF Testing**: Use [[IR Explorer Module]]

**For Visual Feedback**: Add [[LCD Display Setup]]