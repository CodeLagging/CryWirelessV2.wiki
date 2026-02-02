# Installation Guide

## Table of Contents
- [System Preparation](#system-preparation)
- [Core Dependencies](#core-dependencies)
- [WiFi Tools](#wifi-tools)
- [Optional Modules](#optional-modules)
- [Post-Installation](#post-installation)
- [Verification](#verification)

## System Preparation
```bash
sudo apt-get update
sudo apt-get upgrade -y
```

## Core Dependencies
### Python & Build Tools
```bash
sudo apt-get install -y python3 python3-dev python3-pip build-essential git
```

### Python Libraries
```bash
sudo pip3 install --break-system-packages colorama pyserial scapy
```

## WiFi Tools
### Aircrack-ng Suite
```bash
sudo apt-get install -y aircrack-ng iw wireless-tools net-tools rfkill
```

### MDK4
```bash
# Try package manager
sudo apt-get install -y mdk4

# If unavailable, build from source
git clone https://github.com/aircrack-ng/mdk4.git
cd mdk4
make
sudo make install
cd ..
```

### Handshake Tools
```bash
sudo apt-get install -y hcxtools
```

## Optional Modules

### Bluetooth Scanner
```bash
# System packages
sudo apt-get install -y bluetooth bluez libbluetooth-dev libglib2.0-dev

# Python libraries
sudo pip3 install --break-system-packages pybluez bluepy
```

**Note**: If pybluez or bluepy fail to install, the Bluetooth Scanner module will be disabled automatically.

### LCD Display Support
```bash
# I2C tools
sudo apt-get install -y python3-smbus i2c-tools

# LCD library
sudo pip3 install --break-system-packages RPLCD

# Enable I2C
sudo modprobe i2c-dev
echo "i2c-dev" | sudo tee -a /etc/modules
```

### IR Module Extras
```bash
sudo pip3 install --break-system-packages pyperclip
```

## Post-Installation

### Add User to Groups
```bash
sudo usermod -a -G dialout $USER
```

### Clone Repository
```bash
git clone https://github.com/yourusername/CryWireless-V2.git
cd CryWireless-V2
```

### Reboot
```bash
sudo reboot
```

## Verification
```bash
# Test run
sudo python3 main.py

# Check WiFi adapter
iwconfig

# Check monitor mode support
iw list | grep monitor
```

## Troubleshooting Installation
See [[Troubleshooting]] page for common installation issues.

## Platform-Specific Notes
- [[Installation on Raspberry Pi OS]]
- [[Installation on Kali Linux]]
- [[Installation on Ubuntu]]