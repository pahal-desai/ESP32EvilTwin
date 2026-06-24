# ESP32 Evil Twin Project

![ESP32](https://img.shields.io/badge/Platform-ESP32-blue)
![Arduino](https://img.shields.io/badge/Framework-Arduino-green)
![License](https://img.shields.io/badge/License-MIT-orange)

## Overview

This project is an ESP32-based Wi-Fi security research tool created for learning about wireless networks, captive portals, and embedded security concepts.

It demonstrates:

- Wi-Fi network management
- ESP32 web server functionality
- Access point configuration
- Embedded programming
- Security awareness concepts

**Use only on networks you own or have explicit permission to test.**

---

## Features

- ESP32 compatible
- Lightweight web interface
- Embedded web server
- Portable hardware setup
- Simple Arduino IDE deployment

---

## Hardware Requirements

- ESP32 development board
- USB data cable
- Computer

Recommended boards:

- ESP32 DevKit V1
- NodeMCU ESP32

---

## Software Requirements

Install:

- Arduino IDE
- ESP32 board package

---

# Installation

## 1. Install ESP32 Board Support

Open Arduino IDE.

Go to:

```
File → Preferences
```

Add this URL in:

```
Additional Boards Manager URLs
```

```
https://raw.githubusercontent.com/espressif/arduino-esp32/master/package_esp32_index.json
```

Then:

```
Tools → Board → Boards Manager
```

Search:

```
ESP32
```

Install:

```
esp32 by Espressif Systems
```

---

# Uploading Code To ESP32

## 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Open the folder.

---

## 2. Open Project

Open:

```
main.ino
```

with Arduino IDE.

---

## 3. Select Board

Go to:

```
Tools → Board
```

Select:

```
ESP32 Dev Module
```

---

## 4. Select Port

Connect your ESP32.

Go to:

```
Tools → Port
```

Select your ESP32 COM port.

---

## 5. Upload

Click:

```
Upload
```

If the upload fails:

1. Hold the BOOT button
2. Start uploading
3. Release when flashing starts

---

# Serial Monitor

Open:

```
Tools → Serial Monitor
```

Set baud rate:

```
115200
```

---

# Project Structure

```
ESP32-WiFi-Research/
│
├── main.ino
├── README.md
└── assets/
    └── images/
```

---

# Learning Goals

This project explores:

- IoT security
- ESP32 development
- Wireless networking concepts
- Embedded web servers
- Cybersecurity fundamentals

---

# Disclaimer

This project is for educational and authorized security testing purposes only.

Do not use it on networks, devices, or systems without permission.

The author is not responsible for misuse.

---

# Future Improvements

- Improved interface
- Better documentation
- More ESP32 support
- Additional security learning modules

---

# Author
Pahal Desai
