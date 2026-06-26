# Sniffer OS

<p align="center">
  <strong>🛡️ ESP32-Based Portable Security Multi-Tool</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" alt="ESP32"/>
  <img src="https://img.shields.io/badge/Language-MicroPython-green?style=for-the-badge&logo=python" alt="MicroPython"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status"/>
</p>

---

## ⚡ Overview

**Sniffer OS** is a lightweight, menu-driven operating system for the ESP32 microcontroller. It transforms an ESP32 dev board into a portable cybersecurity research tool with an OLED display interface, physical button navigation, and BLE companion app support.

> ⚠️ **Disclaimer:** This project is intended for **educational and authorized security research purposes only**. Unauthorized use of these tools against networks or devices you do not own or have explicit permission to test is **illegal**. The author assumes no liability for misuse.

---

## 📸 Hardware Gallery

<p align="center">
  <img src="images/full_assembly.jpg" width="600" alt="Full Assembly"/>
  <br><em>Complete wiring — ESP32 + PN532 + CC1101 + SSD1306 OLED</em>
</p>

| | |
|:---:|:---:|
| <img src="images/esp32_board.jpg" width="350" alt="ESP32 Board"/> | <img src="images/pn532_nfc_module.jpg" width="350" alt="PN532 NFC Module"/> |
| **ESP32-WROOM-32** — Main MCU | **PN532 NFC Module** — I2C card reader |
| <img src="images/cc1101_subghz.jpg" width="350" alt="CC1101 433MHz"/> | |
| **CC1101 433MHz** — Sub-GHz transceiver with helical antenna | |

---

## 🧰 Features

| Module | Description |
|---|---|
| **NFC Reader** | Scan and store NFC card UIDs using a PN532 module |
| **Saved UIDs** | Browse previously captured NFC UIDs with a scrollable list |
| **Sub-GHz Sniffer** | Monitor sub-GHz radio signals via CC1101 with real-time RSSI bar graph |
| **Deauth Watch** | Detect potential WiFi deauthentication attacks by monitoring AP count spikes |
| **Evil Twin** | Deploy a rogue access point with a captive portal for security awareness demos |
| **Settings** | Tune thresholds, toggle stealth mode, view system info, wipe data |
| **BLE Companion** | Control the device and stream data to a companion web app over Bluetooth |

---

## 🔌 Hardware Requirements

### Components

- **ESP32 Dev Board** (e.g., ESP32-WROOM-32)
- **SSD1306 OLED Display** — 128x64, I2C
- **PN532 NFC Module** — I2C mode
- **CC1101 Sub-GHz Transceiver** — SPI
- **3x Tactile Buttons** — UP / DOWN / SELECT

### Wiring Diagram

```
ESP32 Pin  →  Component
─────────────────────────────
GPIO 22    →  OLED SCL (I2C)
GPIO 21    →  OLED SDA (I2C)
GPIO 18    →  CC1101 SCK (SPI)
GPIO 23    →  CC1101 MOSI (SPI)
GPIO 19    →  CC1101 MISO (SPI)
GPIO 5     →  CC1101 CSN
GPIO 13    →  Button UP (pull-up)
GPIO 12    →  Button DOWN (pull-up)
GPIO 26    →  Button SELECT (pull-up)
```

> **Note:** The PN532 NFC module shares the same I2C bus (GPIO 21/22) as the OLED display.

---

## 🚀 Getting Started

### 1. Flash MicroPython

Download and flash the latest [MicroPython firmware for ESP32](https://micropython.org/download/esp32/).

```bash
esptool.py --chip esp32 erase_flash
esptool.py --chip esp32 --baud 460800 write_flash -z 0x1000 esp32-xxxxxxxx-vX.XX.X.bin
```

### 2. Install Dependencies

Upload the required libraries to your ESP32:

- [`ssd1306.py`](https://github.com/micropython/micropython-lib/blob/master/micropython/drivers/display/ssd1306/ssd1306.py) — OLED driver
- `pn532.py` — NFC driver (PN532 I2C library)
- `flipper_ble.py` — BLE UART service for companion app *(optional)*

You can upload files using [Thonny](https://thonny.org/), [mpremote](https://docs.micropython.org/en/latest/reference/mpremote.html), or [ampy](https://github.com/scientificicecreamfoundation/ampy):

```bash
mpremote cp ssd1306.py :
mpremote cp pn532.py :
mpremote cp main.py :
```

### 3. Power On

After uploading `main.py`, the device will boot into **Sniffer OS** automatically with the boot splash animation.

---

## 🎮 Controls

| Button | Action |
|---|---|
| **UP** (GPIO 13) | Navigate up / Increase value in settings |
| **DOWN** (GPIO 12) | Navigate down / Decrease value in settings |
| **MID** (GPIO 26) | Select / Confirm / Exit sub-mode |

### BLE Commands (Companion App)

| Command | Action |
|---|---|
| `DPAD_UP` | Navigate up |
| `DPAD_DOWN` | Navigate down |
| `DPAD_OK` | Select / Confirm |
| `CLEAR_NFC_VAULT` | Wipe saved NFC UIDs |
| `START_DEAUTH` | Trigger deauth alert (demo) |

---

## ⚙️ Settings

| Setting | Default | Range | Description |
|---|---|---|---|
| Sub-GHz Limit | `195` | 0–255 | RSSI threshold for sub-GHz signal alerts |
| WiFi Threshold | `20` | 0–50 | AP count threshold for deauth detection |
| Stealth Mode | `OFF` | ON/OFF | Dims OLED to minimum brightness |

---

## 📁 Project Structure

```
sniffer-os/
├── main.py            # Main firmware — OS, menus, all tool modules
├── images/            # Hardware photos for documentation
│   ├── full_assembly.jpg
│   ├── esp32_board.jpg
│   ├── pn532_nfc_module.jpg
│   └── cc1101_subghz.jpg
├── ssd1306.py         # SSD1306 OLED I2C driver (dependency)
├── pn532.py           # PN532 NFC I2C driver (dependency)
├── flipper_ble.py     # BLE UART service for companion app (optional)
├── uids.txt           # Auto-generated — stored NFC UIDs
├── LICENSE            # MIT License
└── README.md          # This file
```

---

## 🛣️ Roadmap

- [ ] IR blaster module (TV-B-Gone)
- [ ] BadUSB HID emulation
- [ ] SD card logging
- [ ] Companion web app with real-time RSSI graphing
- [ ] OTA firmware updates over BLE
- [ ] GPS module integration for wardriving

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/ir-blaster`)
3. Commit your changes (`git commit -m 'Add IR blaster module'`)
4. Push to the branch (`git push origin feature/ir-blaster`)
5. Open a Pull Request

---

<p align="center">
  Built with ⚡ MicroPython on ESP32
</p>
