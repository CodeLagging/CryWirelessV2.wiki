# BLE Attack Module

Bluetooth Low Energy spam attacks via UART hardware.

## Overview
Send proximity-based advertisement spam to nearby devices using ESP32 or compatible hardware.

## Attack Types

### 1. SourApple Spam
**Target**: iOS devices (iPhone, iPad, Mac)
**Effect**: Continuous AirPods pairing popups
**Command**: `blespam -t apple`

### 2. Samsung BLE Spam
**Target**: Samsung Galaxy devices
**Effect**: SmartThings pairing notifications
**Command**: `blespam -t samsung`

### 3. Google BLE Spam
**Target**: Android devices
**Effect**: Fast Pair notifications
**Command**: `blespam -t google`

### 4. SwiftPair Spam
**Target**: Windows 10/11 devices
**Effect**: SwiftPair notifications
**Command**: `blespam -t windows`

### 5. Attack All
**Target**: All device types
**Effect**: Cycles through all attack types
**Command**: `blespam -t all`

## Hardware Setup

### Required Hardware
- ESP32 DevKit
- USB cable
- BLE spam firmware

### Firmware Options
1. **ESP32 Marauder** - Recommended
2. **Custom BLE spam firmware**
3. **Flipper Zero** (via serial)

### Flashing Firmware
```bash
# Using esptool
esptool.py --port /dev/ttyUSB0 write_flash 0x0 firmware.bin

# Using Arduino IDE
# Upload sketch to ESP32
```

### Serial Connection
```bash
# Find device
ls -l /dev/ttyUSB* /dev/ttyACM*

# Common ports
/dev/ttyUSB0  # USB-Serial adapter
/dev/ttyACM0  # Native USB devices

# Test connection
screen /dev/ttyUSB0 115200
```

## Usage

### Basic Usage
```bash
# 1. Connect ESP32 to USB
# 2. Start CryWireless
sudo python3 main.py

# 3. Select BLE Attack Module
Module: 2

# 4. Enter serial port (or press Enter for default)
Enter BLE device port [/dev/ttyUSB0]: 

# 5. Select attack
Select BLE attack: 1

# 6. Attack runs until Enter is pressed
Attack Running... Press Enter to stop
```

### Custom Port
```bash
# If not /dev/ttyUSB0
Enter BLE device port: /dev/ttyACM0
```

## Permissions

### Add User to dialout Group
```bash
sudo usermod -a -G dialout $USER
# Logout/login or reboot
```

### Temporary Permission
```bash
sudo chmod 666 /dev/ttyUSB0
```

## Troubleshooting

### Serial Port Not Found
```bash
# List all serial devices
ls -l /dev/tty*

# Check if connected
dmesg | grep tty

# Verify device
lsusb
```

### No Response from Device
- Check baud rate (default: 115200)
- Verify firmware is flashed correctly
- Try different USB port
- Check USB cable (data cable, not charge-only)

### Permission Denied
```bash
# Check permissions
ls -l /dev/ttyUSB0

# Should show: crw-rw---- root dialout

# Add yourself to dialout
sudo usermod -a -G dialout $USER
```

## Advanced Usage

### Custom Commands
Modify `ble_module.py` to send custom commands:
```python
def uart_command(self, cmd):
    s.write((cmd + "\r").encode())
```

### Timing Adjustments
Change attack duration or intervals in firmware.

## Legal & Ethical Use

⚠️ **Legal Warning**
- Only use in controlled environments
- Obtain permission from device owners
- May violate anti-spam laws
- Can disrupt legitimate pairing

✅ **Legitimate Uses**
- Security research
- Testing BLE filtering
- Awareness demonstrations
- Authorized penetration tests

## Technical Details
- **Protocol**: BLE Advertisement packets
- **Range**: ~10-30 meters
- **Frequency**: 2.4GHz (BLE channels)
- **Baud Rate**: 115200
- **Command Format**: ASCII over serial

## Related Pages
- [[ESP32 Setup Guide]]
- [[BLE Spam Firmware]]
- [[Serial Troubleshooting]]