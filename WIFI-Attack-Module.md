# WiFi Attack Module

Comprehensive WiFi penetration testing with dual-band support.

## Overview
The WiFi Attack Module provides network scanning and multiple attack vectors for authorized WiFi security testing.

## Features
- ✅ Dual-band scanning (2.4GHz & 5GHz)
- ✅ Automatic monitor mode
- ✅ Channel hopping
- ✅ 6 attack types
- ✅ Real-time network display

## Prerequisites
- Monitor mode capable WiFi adapter
- aircrack-ng suite
- mdk4
- scapy

## Usage

### Basic Workflow
```bash
# 1. Start CryWireless
sudo python3 main.py
# 2. Select WiFi Attack Module (1)
# 3. Enter interface name
Which WiFi interface to use: wlan1

# 5. Wait for scan (Press Ctrl+C when done)
# 6. Select target network
Pick a network number: 1

# 7. Start attack mode
Start Attack Mode? (y/n): y

# 8. Choose attack type
```

### Attack Types

#### 1. Authentication DoS
Floods target with authentication requests.
```
Attack Mode: 1
```
**Use Case**: Test AP handling of authentication floods

---

#### 2. Michael Countermeasures DoS
Exploits TKIP vulnerability.
```
Attack Mode: 2
```
**Use Case**: Test TKIP implementations

---

#### 3. Packet Fuzzer
Sends malformed packets to crash AP.
```
Attack Mode: 3
Channel to attack: 6
```
**Use Case**: Test AP stability and input validation

---

#### 4. Deauth DoS
Deauthenticates clients from AP.
```
Attack Mode: 4
```
**Use Case**: Test AP resilience to deauth attacks

---

#### 5. Other Attacks
- **Network Flood**: SSID beacon spam
- **WIDS Confusion**: IDS evasion
```
Attack Mode: 5
Select: 1 (Network Flood) or 2 (WIDS)
```

## Advanced Usage

### Custom Interface
```bash
# Use specific adapter
wlan1

# Use monitor interface directly
wlan1mon
```

### Single Band Scanning
Modify `wifi_module.py`:
```python
# 2.4GHz only
channels = list(range(1, 14))

# 5GHz only
channels = [36, 40, 44, 48, ...]
```

### Channel Targeting
For known target channel:
```python
# Lock to specific channel
self.set_channel(6)
# Comment out channel hopping
```

## Tips & Best Practices

### Performance
- Use external USB adapter for attacks
- Close unnecessary processes
- Position adapter for best signal

### Target Selection
- Choose networks with good signal strength
- Verify you have authorization
- Document all testing activities
- Test during approved time windows

### Troubleshooting
See [[WiFi Troubleshooting]]

## Examples

### Example 1: Network Survey
```bash
# Scan only, no attacks
1. Run module
2. Let scan complete
3. Ctrl+C to stop
4. Review network list
5. Exit (0)
```

### Example 2: Deauth Attack
```bash
1. Scan networks
2. Select target
3. Choose attack mode 4 (Deauth)
4. Monitor client disconnections
5. Stop with Ctrl+C
```

## Technical Details
- **Scanning**: Scapy beacon frame capture
- **Monitor Mode**: iw/airmon-ng automation
- **Attacks**: mdk4 command execution
- **Channel Hop**: 0.3s interval, dual-band

## Related Pages
- [[WiFi Troubleshooting]]
- [[Monitor Mode Setup]]
- [[Recommended Adapters]]