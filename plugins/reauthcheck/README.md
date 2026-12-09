# 🛡️ ReAuthCheck


A Metamod plugin designed for Counter-Strike 1.6 servers running on **ReHLDS** to manage, check, and filter client authentication types, protocol versions, and validation statuses.

---

## 📌 Overview

**ReAuthCheck** acts as an auxiliary validation layer for ReHLDS servers. It helps server administrators handle mixed protocol environments (Steam and Non-Steam clients), verify client connection flags, and block unwanted or unauthorized connections before they fully enter the game.

---

## ⚡ Features

- 🔍 **Protocol & Auth Verification:** Inspects client validation methods and protocol states upon connection.
- ⚙️ **Custom Filtering:** Configure rules for handling different user types (Steam, SteamEmu, RevEmu, Valve, etc.).
- 🛠️ **Metamod Integration:** Seamlessly hooks into Metamod-r architecture on ReHLDS.
- 📝 **Detailed Logging:** Tracks client auth attempts and rejection reasons directly to server console logs.

---

## 🚀 Installation

1. Download the latest compiled binaries (`.so` for Linux) ([`reauthcheck_0.1.6.zip`](https://github.com/EXORTEM/goldsrc-archive/releases/download/reauthcheck/reauthcheck_0.1.6.zip)).
2. Place the plugin binary into your server mod directory (e.g., `cstrike/addons/reauthcheck/`).
3. Register the plugin in your **Metamod** plugins file (`cstrike/addons/metamod/plugins.ini`):

   **For Linux:**
   ```ini
   linux addons/reauthcheck/reauthcheck_mm_i386.so
