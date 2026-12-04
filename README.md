<div align="center">

```
  ____        _     _      _       _       _     
 |  _ \ _   _| |__ (_)_  _( )___  | | __ _| |__ 
 | |_) | | | | '_ \| \ \/ // __| | |/ _` | '_ \
 |  _ <| |_| | |_) | |>  < \__ \ | | (_| | |_) |
 |_| \_\__,_|_.__/|_/_/\_\|___/ |_|\__,_|_.__/ 
```

# Rubix'sLab — Android Device Management Tool

**Control, audit and manage Android devices wirelessly from your terminal**

[![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Termux-lightgrey?style=for-the-badge)](https://github.com/anishishotasff/-Android-Device-Management-Tool)
[![ADB](https://img.shields.io/badge/Requires-ADB-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/tools/adb)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)
[![Stars](https://img.shields.io/github/stars/anishishotasff/-Android-Device-Management-Tool?style=for-the-badge)](https://github.com/anishishotasff/-Android-Device-Management-Tool/stargazers)

<br/>

> 🛡️ **For Educational & Personal Use Only**  
> Use only on devices you own or have explicit written permission to access.

<br/>

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Device Setup](#-android-device-setup) • [License](#-license)

</div>

---

## 🗝️ License Key

- 🔐 Key — `rubixhacks`
- 👤 GitHub — [@anishishotasff](https://github.com/anishishotasff)

---

## 📌 What is Rubix'sLab?

**Rubix'sLab** is a Python-based Android Device Management and Security Audit tool built on top of **ADB (Android Debug Bridge)**. It gives you a clean, color-coded terminal menu to remotely manage, monitor, and audit Android devices from your PC — no third-party app needed on the phone.

Connect over **same WiFi** or **USB tethering (OTG)** — just enter the phone's IP address and go.

### Who is it for?

| Audience | Use Case |
|----------|----------|
| 🧑‍💻 Android Developers | Quick device control and log monitoring |
| 🔐 Security Researchers | Audit your own device's security posture |
| 🎓 Students | Learn ADB, Android internals, and mobile security |
| 🖥️ Power Users | Manage and control phones wirelessly |

---

## ✨ Features

### 📱 Device Management

| Option | Feature | Description |
|--------|---------|-------------|
| 1 | **Check Device** | View model, Android version, and battery level |
| 2 | **Connect via IP** | Connect wirelessly — just enter the phone's IP address |
| 3 | **Disconnect Device** | Cleanly disconnect wireless ADB sessions |
| 4 | **Screen Recording** | Record screen and auto-pull to your PC |
| 5 | **Screen Mirror** | Live screen mirroring via `scrcpy` |
| 6 | **Show APK List** | List all installed packages, export to file |
| 7 | **Take Screenshot** | Capture and pull screenshot instantly |
| 8 | **Power Off** | Remotely power off the device |
| 15 | **Reboot Device** | Remotely reboot the device |
| 18 | **Toggle Wi-Fi** | Enable or disable device Wi-Fi remotely |
| 19 | **Check Storage** | View storage usage in human-readable format |
| 20 | **Take Photo** | Trigger camera, capture and auto-pull photo |
| 21 | **Troubleshoot** | Restart ADB server to fix connection issues |
| 23 | **Connection History** | View session connect/disconnect timestamps |

### 📦 App Management

| Option | Feature | Description |
|--------|---------|-------------|
| 9 | **Install APK** | Sideload and install any `.apk` from your PC |
| 10 | **Delete APK** | Uninstall any package by name |
| 16 | **Start App** | Launch any installed app remotely |

### 📂 File Transfer

| Option | Feature | Description |
|--------|---------|-------------|
| 11 | **Pull File** | Copy any file from device to PC |
| 12 | **Push File** | Copy any file from PC to device |

### 📋 Data & Logs

| Option | Feature | Description |
|--------|---------|-------------|
| 13 | **Send SMS** | Open SMS intent with pre-filled number and message |
| 14 | **Dump Contacts** | Extract contacts (Name + Number) to `.txt` |
| 17 | **Get Device Logs** | Pull full `logcat` dump and save locally |

### 🔐 Advanced Security Audit *(Option 22)*

| Sub-Option | Feature | Description |
|-----------|---------|-------------|
| 1 | **Root Detection** | Detect root via multiple methods |
| 2 | **APK Permissions Dump** | List dangerous permissions granted per app |
| 3 | **Device Security Audit** | Check patch level, encryption state, build tags |
| 4 | **Debuggable Apps Scanner** | Find debug-enabled apps (security risk) |
| 5 | **Interactive ADB Shell** | Live terminal shell on the device |
| 6 | **Network Security Check** | Inspect Wi-Fi security + optional nmap scan |
| 7 | **Dump SMS / Call Logs** | Export messages and call records to `.txt` |
| 8 | **Security Log Filter** | Filter logcat for permission denials and violations |
| 9 | **Vulnerability Scanner** | Compare patch date against known risk threshold |
| 10 | **Network Connections Monitor** | View active connections via `netstat` |

---

## 💻 Installation

### ⚡ One-Line Quick Install

| Platform | Command |
|----------|---------|
| **Ubuntu / Debian / Kali** | `sudo apt install -y python3 adb scrcpy git && git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git && cd -Android-Device-Management-Tool && pip3 install -r requirements.txt && python3 rubix.py` |
| **Windows** | Install Python + ADB first, then: `git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git && cd -Android-Device-Management-Tool && pip install -r requirements.txt && python rubix.py` |
| **📱 Termux** | `pkg update && pkg install python git android-tools && git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git && cd -Android-Device-Management-Tool && pip install -r requirements.txt && python rubix.py` |

---

### 🐧 Linux — Ubuntu / Debian / Kali

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3 python3-pip adb scrcpy git -y
git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git
cd -Android-Device-Management-Tool
pip3 install -r requirements.txt
python3 rubix.py
```

---

### 🪟 Windows 10 / 11

**Step 1 — Install Python 3**
1. Download from https://python.org/downloads
2. ✅ Check **"Add Python to PATH"** before installing

**Step 2 — Install ADB**
```powershell
winget install Google.PlatformTools
```

**Step 3 — Install scrcpy** *(optional — for Screen Mirror)*
```powershell
winget install Genymobile.scrcpy
```

**Step 4 — Clone and run**
```powershell
git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git
cd -Android-Device-Management-Tool
pip install -r requirements.txt
python rubix.py
```

---

### 📱 Termux

```bash
pkg update && pkg upgrade -y
pkg install python git android-tools nmap -y
git clone https://github.com/anishishotasff/-Android-Device-Management-Tool.git
cd -Android-Device-Management-Tool
pip install -r requirements.txt
python rubix.py
```

> ⚠️ Screen Mirror (Option 5) does not work in Termux — all other features work normally.

---

## 📲 Android Device Setup

### Connect via IP (WiFi or OTG)

1. On the phone go to **Settings → Developer Options** → enable **Wireless debugging**
2. Find the phone's IP: **Settings → About phone → Status → IP address**
3. Run `rubix.py` → select **`[2] Connect via IP`** → type the IP → done

> Works on same WiFi and USB tethering (OTG) — same steps either way.

### Enable Developer Options

```
Settings → About Phone → Tap "Build Number" 7 times
→ Go back → Developer Options → Enable Wireless debugging
```

---

## 🚀 Usage

```bash
# Linux / macOS
python3 rubix.py

# Windows
python rubix.py

# Termux
python rubix.py
```

Enter license key: `rubixhacks`

**Main Menu:**

```
[1] Check Device            [2] Connect via IP         [3] Disconnect Device
[4] Screen Recording        [5] Screen Mirror          [6] Show APK List
[7] Take Screenshot         [8] Power Off              [9] Install APK
[10] Delete APK             [11] Pull File             [12] Push File
[13] Send SMS               [14] Dump Contacts         [15] Reboot Device
[16] Start App              [17] Get Device Logs       [18] Toggle Wi-Fi
[19] Check Storage          [20] Take Photo            [q] Quit
[21] Troubleshoot Connection
[22] Unlock Advanced Security Tools
[23] View Device Connection History
```

---

## 📂 Output Files

| Filename | Generated By |
|----------|-------------|
| `screen.png` | Take Screenshot |
| `record.mp4` | Screen Recording |
| `apk_list.txt` | Show APK List |
| `contacts.txt` | Dump Contacts |
| `device_log.txt` | Get Device Logs |
| `storage_info.txt` | Check Storage |
| `sms_logs.txt` | Dump SMS |
| `call_logs.txt` | Dump Call Logs |
| `connection_log.txt` | Connection session log |

---

## 📋 Dependencies

| Dependency | Required | Install |
|-----------|----------|---------|
| Python 3.7+ | ✅ | `sudo apt install python3` |
| colorama | ✅ | `pip install colorama` |
| ADB | ✅ | `sudo apt install adb` |
| scrcpy | ⚪ Optional | `sudo apt install scrcpy` |
| nmap | ⚪ Optional | `sudo apt install nmap` |

```bash
pip install -r requirements.txt
```

---

## 📜 License

MIT License — Copyright (c) 2024 anishishotasff

---

## ⚠️ Disclaimer

> Use only on devices you own or have explicit written permission to access.  
> Unauthorized access to someone else's device is illegal.  
> The author holds zero liability for misuse of this tool.

---

<div align="center">

👨‍💻 **Made by [anishishotasff](https://github.com/anishishotasff)**

[![GitHub](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anishishotasff)

</div>
