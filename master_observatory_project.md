# KirbyAstro Observatory Control Center — Master Project Document
**Version:** 2.0  
**Date:** 2026-02-05  
**Owner:** Kyle  
**Status:** Active Development

---

## 0. How to Use This Document

This file is the **single source of truth** for the entire observatory automation project. It is shared across three AI assistants:

| Tool | Role | Use For |
|------|------|---------|
| **Cursor** | Hands-on pair programmer | Editing files, refactors, writing modules, fixing errors — lives in the repo |
| **Claude** | Systems architect & teacher | Designs, diagrams, safety logic, code reviews, integration planning |
| **Perplexity** | Researcher & external checker | Library lookups, best-practice validation, hardware datasheet questions |

**Rules for all models:**
1. Read this document first before making changes or suggestions.
2. Do not contradict safety interlocks (Section 5) under any circumstances.
3. Flag if you discover information here that is outdated.
4. When creating code, respect the file structure in Section 8.
5. When suggesting hardware changes, check the parts inventory in Section 3 first.

---

## 1. Project Goal

Build a fully automated dual-telescope astrophotography observatory that:

1. **Dashboard** — A local web GUI to see and manually control all devices (roof, flap, cameras, telescope power, sensors, weather).
2. **NINA Integration** — Expose ASCOM Alpaca endpoints so NINA can orchestrate automated imaging sequences, including dome open/close, safety checks, and telescope power.

---

## 2. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        LOCAL NETWORK                            │
│                                                                 │
│  ┌──────────────────────┐     ┌───────────────────────┐        │
│  │  NINA (Windows PC)   │────▶│  ASCOM Alpaca API     │        │
│  │  Telescope Control   │     │  (Pi :11111)          │        │
│  └──────────────────────┘     └───────────┬───────────┘        │
│                                           │                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Raspberry Pi 4 — 192.168.1.70               │  │
│  │  ┌────────────┐  ┌────────────┐  ┌───────────────────┐  │  │
│  │  │ Flask Web  │  │ ASCOM      │  │ OTBR (Thread      │  │  │
│  │  │ Dashboard  │  │ Alpaca     │  │ Border Router)    │  │  │
│  │  │ :5000      │  │ Server     │  │ :8080             │  │  │
│  │  └─────┬──────┘  └─────┬──────┘  └────────┬──────────┘  │  │
│  │        │               │                   │              │  │
│  │        ▼               ▼                   ▼              │  │
│  │  ┌──────────┐   ┌──────────┐    ┌──────────────────┐    │  │
│  │  │ 52Pi     │   │ Camera   │    │ SONOFF Dongle    │    │  │
│  │  │ I2C HAT  │   │ Module   │    │ (USB) EFR32MG21  │    │  │
│  │  │ 0x10     │   │          │    └────────┬─────────┘    │  │
│  │  └────┬─────┘   └────┬─────┘             │              │  │
│  └───────┼──────────────┼───────────────────┼──────────────┘  │
│          │              │                   │                   │
│          ▼              ▼                   ▼ Thread Mesh       │
│  ┌───────────┐  ┌────────────┐   ┌─────────────────────────┐  │
│  │ OONO      │  │ AllSky     │   │ MG24 Sense (×4 sensors) │  │
│  │ Reversing │  │ .75        │   │ MG24 (×2 power relays)  │  │
│  │ Relays    │  │ Inwerang   │   └─────────────────────────┘  │
│  └─────┬─────┘  │ .77        │                                 │
│        ▼        └────────────┘                                 │
│  ┌───────────┐                                                 │
│  │ Roof &    │                                                 │
│  │ Flap      │                                                 │
│  │ Actuators │                                                 │
│  └───────────┘                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Hardware Inventory

### In Use / Operational

| Component | Model | Specs | Status |
|-----------|-------|-------|--------|
| Control Pi | Raspberry Pi 4 8GB, 128GB SD | IP 192.168.1.70, SSH `kirbyao@192.168.1.70` | ✅ Running |
| Relay HAT | 52Pi EP-0099 | 4-ch I2C relay, addr 0x10, bus 1 | ✅ Mounted on Pi |
| SONOFF Dongle | Zigbee 3.0 & Thread Lite (EFR32MG21) | USB to Pi, Thread Border Router | ✅ Working — network "OpenThread-3179" Ch17 |
| Roof Actuator | ECO-WORTHY 12" linear actuator | 3000N, 12V DC, 20mm/s, IP65 | ✅ Wired to relay 1 via OONO |
| Flap Actuator | ECO-WORTHY 12" (same) | Same specs | ✅ Wired to relay 2 via OONO |
| OONO Reversing Relays | ×2 modules | 12V DC, 10A, self-holding | ✅ Wired |
| AllSky Camera | Raspberry Pi 4 + AllSky software | IP 192.168.1.75, hostname `kastro1` | ✅ Running |
| IP Security Camera | Inwerang 5MP Bullet | IP 192.168.1.77, RTSP, PoE, ONVIF | ✅ Running |
| PoE Switch | TP-Link TL-SG1005P | 5-port Gigabit PoE | ✅ Running |
| 2.5G Switch | TP-Link TL-SG108S-M2 | 8-port Multi-Gig | ✅ Running |
| Battery | 50Ah LiFePO4 | Smart charger + UPS setup | ✅ Running |
| Fuse Block | Blue Sea Systems 5026 | Central distribution, 2 feet from battery | ✅ Wired |
| DC-USB Converter | 12V/24V → 5V 8A, 4-port USB | Powers sensors and peripherals | ✅ Running |

### Ready to Build (Have Parts)

| Component | Model | Qty | Purpose |
|-----------|-------|-----|---------|
| XIAO MG24 Sense | Seeed Studio | 6 | Tilt/position sensors (4 needed, 2 spare) |
| XIAO MG24 (regular) | Seeed Studio | 3 | Telescope power switches (2 needed, 1 spare) |
| HiLetgo 5V 30A Relay | Optocoupler isolated | 2 | Telescope power control (AM5, AM3) |
| GeeekPi 4-Ch Relay Board | For Raspberry Pi | 1 | Additional relay capacity TBD |

### Not Currently Being Used

| Component | Model | Notes |
|-----------|-------|-------|
| Shelly 1 Gen4 | Smart relay | Removed from architecture |
| XIAO ESP32C6 | Seeed Studio | Originally planned as Thread Border Router — replaced by SONOFF+OTBR |
| XIAO ESP32C3 | 3-pack | No current role — WiFi only, no Thread |
| DC 5V USB-C Buck | 5A 25W waterproof | Spare — not installed |

### On Order / Planned Purchase

| Component | Purpose | Status |
|-----------|---------|--------|
| LUNATICOASTRO CloudWatcher | Cloud/rain safety sensor | Planned purchase |

---

## 4. Network Map

| Device | IP Address | Access | Notes |
|--------|-----------|--------|-------|
| Control Pi | 192.168.1.70 | SSH: `kirbyao@192.168.1.70` | Main controller |
| Flask Dashboard | 192.168.1.70:5000 | Browser | Web control GUI |
| OTBR Web UI | 192.168.1.70:8080 | Browser | Thread network management |
| ASCOM Alpaca | 192.168.1.70:11111 | REST API | NINA integration (planned) |
| AllSky Camera | 192.168.1.75 | `http://192.168.1.75/allsky/index.php` | Dedicated Pi, hostname `kastro1` |
| IP Camera | 192.168.1.77 | RTSP, user: `KirbyAstroCam1`, pass: `1212` | Inwerang 5MP Bullet |
| Thread Network | — | "OpenThread-3179", Channel 17 | Via SONOFF USB dongle on Pi |

---

## 5. Safety Systems — NON-NEGOTIABLE

> ⚠️ **ALL MODELS: Never generate code that bypasses these interlocks.**

### Sequential Interlock Logic

**OPENING sequence:**
1. Open front flap (relay 2 ON)
2. Wait 5 seconds
3. Open roof (relay 1 ON)
4. Both relays remain ON

**CLOSING sequence:**
1. Close roof (relay 1 OFF)
2. Wait 5 seconds
3. Close front flap (relay 2 OFF)
4. Both relays remain OFF

**Why:** The front flap MUST open before the roof and close after the roof. Violating this order damages equipment.

### Emergency Stop
- Turns OFF all relays immediately
- Resets `operation_in_progress` flag
- Available via web interface at all times

### Manual Override
- Bypasses sequential checks for troubleshooting
- Operator assumes full responsibility
- Sets individual relay states independently

---

## 6. Software Stack

### On the Raspberry Pi (192.168.1.70)

| Layer | Technology | Notes |
|-------|-----------|-------|
| OS | Raspberry Pi OS (Debian-based) | Standard install |
| Control App | Python 3 + Flask | `observatory_control_i2c.py` at `/home/kirbyao/` |
| I2C Library | `smbus` (NOT RPi.GPIO) | Critical: 52Pi HAT requires I2C, not GPIO |
| Thread BR | OpenThread Border Router (OTBR) | Via SONOFF USB dongle |
| Service | `systemd` (`observatory.service`) | Auto-start on boot |
| Future | ASCOM Alpaca server | REST API on port 11111 |

### On XIAO MG24 Boards (Firmware)

| Layer | Technology | Notes |
|-------|-----------|-------|
| IDE | Arduino IDE (on MacBook) | Board URL: `https://files.seeedstudio.com/arduino/package_seeedstudio_boards_index.json` |
| IMU Library | **`LSM6DS3`** (NOT SparkFun LSM6DS3) | Critical: wrong library = IMU won't initialize |
| IMU Chip | LSM6DS3TR-C | I2C addr 0x6A, WHO_AM_I = 0x6A |
| Networking | Thread (OpenThread) | Joins "OpenThread-3179" via SONOFF border router |
| Protocol | CoAP | REST-like endpoints over Thread mesh |

### Development Machine (MacBook Pro)

| Tool | Purpose |
|------|---------|
| Arduino IDE | Flash firmware to XIAO boards |
| Cursor AI | Pair programming, file editing, module writing, error fixing |
| Claude (this) | Architecture, design, safety logic, code review |
| Perplexity | Research, library lookup, best practices, datasheet questions |
| SSH | `ssh kirbyao@192.168.1.70` |
| SCP | File transfer to Pi |
| Browser | Dashboard at `http://192.168.1.70:5000` |

---

## 7. Current State of Each Subsystem

### ✅ Complete & Working

| Subsystem | Details |
|-----------|---------|
| Pi + Relay HAT | I2C communication at 0x10, 4-channel relay control |
| Roof/Flap Actuators | 12" linear actuators via OONO reversing relays |
| Safety Interlocks | Sequential open/close with 5s delays |
| Manual Override | Individual relay control via web GUI |
| Emergency Stop | All relays OFF, flag reset |
| Flask Web Interface | Basic control at :5000 |
| SONOFF Thread Dongle | OTBR running, Thread network "OpenThread-3179" active |
| MG24 Sense IMU | Tilt sensing firmware proven (LSM6DS3 library, pitch/roll working) |

### 🔄 In Progress

| Subsystem | Status | Blocker |
|-----------|--------|---------|
| Camera Integration | AllSky + Inwerang feeds attempted, not fully working in dashboard | Python module loading issues on Pi |
| Thread Sensor Firmware | IMU works over serial, Thread mesh join not yet tested | Need to flash Thread-enabled firmware to MG24 |
| Tilt Sensor Calibration | Concept designed (web-based calibration via Pi) | Firmware not yet Thread-capable |

### 📋 Planned (Not Started)

| Subsystem | Dependencies |
|-----------|-------------|
| Telescope Power Control (AM5/AM3) | MG24 + HiLetgo relay wiring, Thread firmware |
| ASCOM Alpaca Server | Flask endpoint implementation, NINA testing |
| CloudWatcher Weather | Hardware purchase + serial integration |
| Enhanced Dashboard | All subsystems feeding data |
| NINA Automated Sequences | ASCOM Alpaca + weather safety + sensor feedback |

---

## 8. File & Code Structure

### On the Raspberry Pi (`/home/kirbyao/`)

```
/home/kirbyao/
├── observatory_control_i2c.py    ← Main Flask app (CURRENT WORKING CODE)
├── observatory_cameras.py        ← Camera module (created, has loading issues)
├── templates/
│   └── index.html                ← Web dashboard template
└── observatory.service           ← systemd unit file (if configured)
```

### Firmware (Arduino IDE on MacBook)

```
firmware/
├── tilt_sensor/
│   ├── observatory_roof_sensor.ino      ← Sensor #1: Roof position
│   ├── observatory_flap_sensor.ino      ← Sensor #2: Flap position
│   ├── observatory_am5_sensor.ino       ← Sensor #3: AM5 mount
│   └── observatory_am3_sensor.ino       ← Sensor #4: AM3 mount
└── power_switch/
    ├── observatory_am5_power.ino        ← Power relay for AM5 telescope
    └── observatory_am3_power.ino        ← Power relay for AM3 telescope
```

All sensor firmwares share the same base code with different `DEVICE_ID`, `DEVICE_NAME`, and calibration defaults.

### Project Documentation (this repo)

```
project/
├── master_observatory_project.md        ← THIS FILE (single source of truth)
├── observatory_system_architecture.md   ← Detailed hardware/software architecture
├── observatory_task_board.md            ← Sprint planning and priorities
├── observatory_workflow.md              ← Development workflow and decision trees
├── observatory_troubleshooting.md       ← FAQ and debugging guides
├── thread_network_quick_ref.md          ← Thread subsystem quick reference
├── thread_network_hardware_guide.md     ← Wiring diagrams and assembly
├── thread_network_code_spec.md          ← Firmware architecture spec
└── observatory_control_i2c.py           ← Reference copy of main control code
```

---

## 9. Relay Map

### 52Pi EP-0099 I2C Relay HAT (on Pi)

| Channel | Assignment | Wiring | Status |
|---------|-----------|--------|--------|
| Relay 1 | Roof actuator | → OONO reversing relay → 12" actuator | ✅ In use |
| Relay 2 | Front flap actuator | → OONO reversing relay → 12" actuator | ✅ In use |
| Relay 3 | Available | — | Reserved |
| Relay 4 | Available | — | Reserved |

Control via I2C:
```python
import smbus
bus = smbus.SMBus(1)
bus.write_byte_data(0x10, 1, 0xFF)  # Relay 1 ON
bus.write_byte_data(0x10, 1, 0x00)  # Relay 1 OFF
```

### Telescope Power Relays (planned, via Thread mesh)

| Relay | Board | Assignment | Load |
|-------|-------|-----------|------|
| HiLetgo #1 | XIAO MG24 | AM5 telescope PC power | 10A @ 12V |
| HiLetgo #2 | XIAO MG24 | AM3 telescope PC power | 10A @ 12V |

**Critical:** Must use 5V trigger relays. 12V trigger versions will NOT work with 3.3V GPIO.

---

## 10. Power Distribution

```
50Ah LiFePO4 Battery (+ Smart Charger)
    │
    ▼
Blue Sea 5026 Fuse Block
    ├── AM5 Mount: 16ft, 10AWG, 10A fuse
    ├── AM3 Mount: 16ft, 10AWG, 10A fuse
    ├── 12V→5V USB Hub: 10ft, 14AWG, 5A fuse (powers all XIAO boards)
    ├── Roof OONO Relay: switched by 52Pi relay 1
    ├── Flap OONO Relay: switched by 52Pi relay 2
    ├── PoE Switch (cameras, etc.)
    └── 12V→19V Converter: 10A (AM5 computer)
```

---

## 11. Thread Mesh Network Details

### Network Configuration
- **Network Name:** OpenThread-3179
- **Channel:** 17
- **Border Router:** SONOFF EFR32MG21 dongle via USB on Pi
- **OTBR Software:** OpenThread Border Router on Pi
- **OTBR Web UI:** http://192.168.1.70:8080
- **Protocol:** Thread → CoAP → Pi HTTP REST

### Planned Thread Devices

| # | Device | Board | Role | Status |
|---|--------|-------|------|--------|
| 1 | Roof Tilt Sensor | MG24 Sense | Detect roof open/closed | Ready to build |
| 2 | Flap Tilt Sensor | MG24 Sense | Detect flap open/closed | Ready to build |
| 3 | AM5 Mount Sensor | MG24 Sense | Detect parked/tracking | Ready to build |
| 4 | AM3 Mount Sensor | MG24 Sense | Detect parked/tracking | Ready to build |
| 5 | AM5 Power Switch | MG24 + relay | Remote telescope power | Ready to build |
| 6 | AM3 Power Switch | MG24 + relay | Remote telescope power | Ready to build |

### CoAP Endpoints (per device)

**Tilt sensors:**
```
GET  coap://[sensor-ip]/sensor/tilt      → {"pitch": 45.2, "roll": 3.1, "temp": 18.5}
GET  coap://[sensor-ip]/sensor/position  → {"state": "OPEN"} or {"state": "CLOSED"}
POST coap://[sensor-ip]/calibrate        → Set CLOSED/OPEN angle thresholds
```

**Power switches:**
```
GET  coap://[switch-ip]/switch/state     → {"state": "ON"} or {"state": "OFF"}
POST coap://[switch-ip]/switch/control   → {"state": "ON"} or {"state": "OFF"}
POST coap://[switch-ip]/emergency_off    → Immediate OFF
```

---

## 12. ASCOM Alpaca Integration (Planned)

NINA communicates with the observatory via ASCOM Alpaca REST API on port 11111.

### Device Types to Implement

| ASCOM Type | Maps To | Endpoints |
|-----------|---------|-----------|
| Dome | Roof + Flap (shared) | `openshutter`, `closeshutter`, `shutterstatus`, `abortslew` |
| Switch | Telescope power per mount | `getswitchvalue`, `setswitchvalue` |
| SafetyMonitor | CloudWatcher weather | `issafe` |

### NINA Sequence Flow
```
1. NINA checks SafetyMonitor → issafe == true
2. NINA commands Dome → openshutter (triggers sequential interlock)
3. NINA polls Dome → slewing == false (wait for completion)
4. NINA commands Switch → telescope power ON
5. NINA runs imaging sequence
6. NINA commands Switch → telescope power OFF
7. NINA commands Dome → closeshutter (triggers sequential interlock)
```

---

## 13. Camera Integration

### AllSky Camera
- **Hardware:** Dedicated Raspberry Pi 4 at 192.168.1.75 (hostname: `kastro1`)
- **Software:** [AllskyTeam/allsky](https://github.com/AllskyTeam/allsky)
- **Access:** `http://192.168.1.75/allsky/index.php`
- **Integration:** HTTP image fetch into dashboard (attempted, needs debugging)

### Inwerang Security Camera
- **Model:** 5MP Bullet IP Camera
- **IP:** 192.168.1.77
- **Credentials:** user `KirbyAstroCam1` / pass `1212`
- **Protocols:** RTSP, ONVIF, H.265/H.264
- **Integration:** RTSP snapshot via ffmpeg into dashboard (attempted, needs debugging)

### Camera Integration Status
The camera module (`observatory_cameras.py`) was created but encountered issues where the code wasn't loading properly into the running Flask app. This needs systematic debugging — likely a file path or import issue on the Pi.

---

## 14. Critical Lessons Learned

These are hard-won discoveries. All models should internalize them.

| # | Lesson | Impact |
|---|--------|--------|
| 1 | 52Pi relay HAT uses **I2C** (smbus), NOT GPIO | Code that uses RPi.GPIO will silently fail |
| 2 | MG24 Sense IMU requires **`LSM6DS3` library**, NOT `SparkFun LSM6DS3` | Wrong library = IMU doesn't initialize |
| 3 | Must use **5V trigger relays** for 3.3V GPIO | 12V trigger relays won't activate |
| 4 | Sequential safety interlocks are **non-negotiable** | Flap before roof open, roof before flap close |
| 5 | **USB-C constant power** beats batteries for reliability | Observatory runs all night |
| 6 | **Thread mesh > mixed WiFi** for sensor network | Unified architecture, self-healing |
| 7 | ESP32C6 as Thread BR was **unstable** via Arduino | SONOFF dongle + OTBR is the correct approach |
| 8 | ESP32C6 Thread BR needs **ESP-IDF** not Arduino | Arduino OpenThread library crashes |
| 9 | Always **test voltage compatibility** before ordering parts | Prevents wasted time and money |
| 10 | Camera integration on Pi requires **careful module loading** | Import paths and process management matter |

---

## 15. Development Roadmap

### Phase 1: Core Control ✅ COMPLETE
- Pi + relay HAT + actuators + safety interlocks + web GUI

### Phase 2: Thread Sensor Network 🔄 IN PROGRESS
- [x] SONOFF dongle installed, OTBR running, Thread network active
- [x] MG24 Sense IMU tested and working (serial, correct library identified)
- [ ] Flash Thread-enabled firmware to first MG24 Sense (roof sensor)
- [ ] Verify Thread mesh join via OTBR
- [ ] CoAP endpoint communication from Pi
- [ ] Build remaining 3 tilt sensors
- [ ] Build 2 power switches
- [ ] Mount sensors on equipment
- [ ] Web-based calibration system

### Phase 3: Camera & Dashboard Enhancement
- [ ] Debug camera module loading on Pi
- [ ] AllSky feed in dashboard
- [ ] Inwerang RTSP feed in dashboard
- [ ] Real-time sensor data display
- [ ] Telescope power controls in UI

### Phase 4: ASCOM Alpaca + NINA
- [ ] Implement Dome device endpoints
- [ ] Implement Switch device endpoints
- [ ] Implement SafetyMonitor endpoints
- [ ] Test with NINA connection
- [ ] Automated imaging sequence validation

### Phase 5: Weather Safety
- [ ] Purchase and install CloudWatcher
- [ ] Serial data parsing
- [ ] Safety thresholds and automated shutdown
- [ ] Feed into SafetyMonitor for NINA

---

## 16. Quick Commands Reference

```bash
# SSH to Pi
ssh kirbyao@192.168.1.70

# Check I2C devices
i2cdetect -y 1                    # Should show 0x10

# Restart observatory service
sudo systemctl restart observatory
sudo systemctl status observatory

# View live logs
sudo journalctl -u observatory -f

# Check OTBR status
sudo systemctl status otbr-agent

# Check SONOFF dongle detected
lsusb                              # Look for Silicon Labs

# Test relay manually (Python)
python3 -c "import smbus; bus=smbus.SMBus(1); bus.write_byte_data(0x10,1,0xFF)"  # ON
python3 -c "import smbus; bus=smbus.SMBus(1); bus.write_byte_data(0x10,1,0x00)"  # OFF

# Web interfaces
# Dashboard:    http://192.168.1.70:5000
# OTBR:         http://192.168.1.70:8080
# AllSky:       http://192.168.1.75/allsky/index.php
# IP Camera:    http://192.168.1.77

# Arduino IDE board URL (for MG24):
# https://files.seeedstudio.com/arduino/package_seeedstudio_boards_index.json
# Board: Seeed XIAO MG24 Sense
# Baud: 115200
```

---

## 17. Model-Specific Instructions

### For Cursor (Pair Programmer)

You will be working directly in the codebase. Key things to know:

- **Pi code lives at:** `/home/kirbyao/` — edit via SSH or remote session
- **Firmware lives in:** Arduino IDE projects on Kyle's MacBook
- **I2C, not GPIO:** The relay HAT uses `smbus.write_byte_data(0x10, channel, value)` — never use `RPi.GPIO` for the 52Pi HAT
- **IMU Library:** Use `LSM6DS3` (by Adafruit or generic), NOT `SparkFun LSM6DS3`
- **Safety interlocks:** Never remove or reduce delay times in sequential operations
- **Test incrementally:** Don't refactor the entire Flask app at once — make small, testable changes
- **Camera debugging priority:** The camera module import/loading issue on the Pi is a known blocker — systematic debugging needed
- **Thread firmware:** When writing MG24 firmware, each device uses the same base code with different `DEVICE_ID` and `DEVICE_NAME` constants

### For Claude (Architect)

You are the design authority and reviewer:

- **Review all architecture changes** before Cursor implements them
- **Maintain this master document** — update it when the project state changes
- **ASCOM Alpaca design** is your primary upcoming deliverable
- **Safety logic review** — any changes to interlock sequences must be reviewed here first
- **Thread integration design** — how CoAP data flows from sensors through OTBR to Flask to the dashboard
- **NINA workflow planning** — sequence of API calls NINA will make

### For Perplexity (Researcher)

You are the external knowledge validator:

- **Library compatibility:** Verify that recommended Arduino/Python libraries work with specific hardware
- **ASCOM Alpaca spec:** Find the official specification and example implementations
- **Thread/CoAP examples:** Find working CoAP implementations for MG24/Silicon Labs boards
- **CloudWatcher API:** Research the serial protocol and existing Python integrations
- **Best practices:** Validate architectural decisions against community experience
- **Datasheets:** Locate hardware specs when voltage/current/pinout questions arise

---

## 18. Open Questions

1. **Camera module loading:** Why doesn't `observatory_cameras.py` load properly into the Flask app on the Pi? (Import path? Process not restarted? File not in right directory?)
2. **Thread firmware for MG24:** What is the minimal working Thread+CoAP firmware for XIAO MG24 Sense using Arduino IDE?
3. **ASCOM Alpaca on Linux:** What's the best Python library for implementing an Alpaca server? (`alpyca`? Custom Flask routes?)
4. **GeeekPi 4-ch relay board:** Is this needed given we already have the 52Pi HAT? Possible use for additional channels?
5. **CoAP client on Pi:** What Python library should the Pi use to query CoAP endpoints on Thread devices through OTBR?

---

## 19. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-02 | Initial skill documents created (split across 4 files) |
| 2.0 | 2026-02-05 | Consolidated into single master document. Updated: SONOFF dongle working, Thread network active, AllSky IP changed to .75, ESP32C6/C3 removed from active use, MG24 IMU library corrected, camera integration status updated, Cursor/Claude/Perplexity workflow defined |

---

*This document is alive. Update it after each work session.*
