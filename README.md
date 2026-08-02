# 🎮 HLDS (Half-Life Dedicated Server) Containerized / Dedicated Setup

[![GitHub License](https://img.shields.io/github/license/EXORTEM/hlds?style=flat-square&color=red)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/EXORTEM/hlds?style=flat-square&color=red)](https://github.com/EXORTEM/hlds/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/EXORTEM/hlds?style=flat-square&color=red)](https://github.com/EXORTEM/hlds/network/members)
[![Engine](https://img.shields.io/badge/Engine-ReHLDS%20%2F%20GoldSrc-darkred?style=flat-square)](#features)

A streamlined, high-performance, and fully configurable Half-Life Dedicated Server (HLDS) deployment environment designed for **Counter-Strike 1.6**, **Half-Life**, and other **GoldSrc engine mods**.

---

## 📑 Table of Contents

- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
  - [Using Docker (Recommended)](#using-docker-recommended)
  - [Manual Linux Setup](#manual-linux-setup)
- [Configuration & Environment Variables](#-configuration--environment-variables)
- [Server Architecture & Plugins](#-server-architecture--plugins)
  - [Installing AMX Mod X Plugins](#installing-amx-mod-x-plugins)
  - [FastDL Setup](#fastdl-setup)
- [Console Commands & RCON](#-console-commands--rcon)
- [Troubleshooting & Performance Tuning](#-troubleshooting--performance-tuning)
- [Contributing](#-contributing)
- [License](#-license)

---

## ⚡ Features

- 🚀 **Modern GoldSrc Stack:** Compatible with standard HLDS or modern **ReHLDS** / **ReGameDLL** core components for anti-exploit protection, fix for buffer overflows, and high SYS_TICKS.
- 📦 **Docker Ready:** Deploy isolated, lightweight instances instantly with zero leftover system dependencies.
- ⚙️ **Auto-Updating / SteamCMD:** Integrated SteamCMD workflow for seamless app fetching and updates (`app_id: 90`).
- 🛠️ **Pre-configured Extensions:** Includes support/hooks for **Metamod-P / Metamod-r** and **AMX Mod X**.
- 🌐 **FastDL Ready:** Built-in options to link external HTTP FastDL endpoints for rapid resource downloading (maps, models, sounds).

---

## 📋 Prerequisites

Before running the server, ensure you have the following installed on your system:

### For Docker Deployment
- **Docker Engine** `20.10+`
- **Docker Compose** `v2+`

### For Bare-Metal / Linux Deployment
- **Linux OS** (Ubuntu 20.04/22.04 LTS, Debian 11/12, or CentOS)
- **32-bit Architecture Libraries** (Required for SteamCMD / HLDS binaries):
  ```bash
  sudo dpkg --add-architecture i386
  sudo apt-get update
  sudo apt-get install -y lib32gcc-s1 lib32stdc++6 lib32z1 libc6:i386
