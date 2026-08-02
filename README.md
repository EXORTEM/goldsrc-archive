# 📦 HLDS (Half-Life Dedicated Server) Build Archive

[![GitHub License](https://img.shields.io/github/license/EXORTEM/hlds?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/EXORTEM/hlds?style=flat-square)](https://github.com/EXORTEM/hlds/stargazers)

A clean, direct download repository and mirror archive for **HLDS (Half-Life Dedicated Server)** binaries and core files.

---

## 📌 Overview

Installing HLDS via **SteamCMD** (`app_id: 90`) is notoriously unreliable, frequently throwing, incomplete downloads, update loops. 

This repository provides ready-to-use, verified **HLDS server builds** so hosters, developers, and server admins can quickly fetch clean server files without depending on SteamCMD.

---

## ⚡ Features

- 🛑 **Bypass SteamCMD Bugs:** Skip broken `App 90` manifests, download timeouts, and missing file issues.
- 📁 **Clean Engine Files:** Includes base server binaries (`hlds`, `hlds.exe`, `swds.dll`, etc.) for Linux.
- 📦 **Pre-Packaged Builds:** Download pre-extracted directory trees or single archives ready to unpack and launch.
- 🎮 **Multi-Mod Ready:** Compatible base engine structures for Counter-Strike 1.6, Half-Life (Valve), Day of Defeat, and other GoldSrc mods.

---

## 📥 Direct Download Links

| Build Version | Direct Download (`wget`) | Notes |
| :--- | :--- | :--- |
| **HLDS Build 8684** | `wget https://github.com/EXORTEM/hlds/releases/download/8684/hlds_build_8684.zip` | Engine update release |
| **HLDS Build 8308** | `wget https://github.com/EXORTEM/hlds/releases/download/8308/hlds_build_8308.zip` | Engine update release |
| **HLDS Build 8196** | `wget https://github.com/EXORTEM/hlds/releases/download/8196/hlds_build_8196.zip` | Engine update release |
| **HLDS Build 8177** | `wget https://github.com/EXORTEM/hlds/releases/download/8177/hlds_build_8177.zip` | Engine update release |
| **HLDS Build 7882** | `wget https://github.com/EXORTEM/hlds/releases/download/7882/hlds_build_7882.zip` | ⚠️ **Last known version compatible with dproto v0.9.582** |
| **HLDS Build 7559** | `wget https://github.com/EXORTEM/hlds/releases/download/7559/hlds_build_7559.zip` | Legacy build |

> ℹ️ **Important Compatibility Note:**  
> **Build 7882** is the final HLDS engine version compatible with the last official release of **dproto** (`v0.9.582`). If your server stack relies on dproto for dual-protocol (v47/v48) validation, build 7882 is required.

## 🚀 Quick Start / How to Use

### 1. Direct Download

You can clone this repository directly or grab the latest release archive to get the full HLDS directory:

```bash
# Clone the repository directly to your machine
git clone [https://github.com/EXORTEM/hlds.git](https://github.com/EXORTEM/hlds.git) /path/to/hlds
