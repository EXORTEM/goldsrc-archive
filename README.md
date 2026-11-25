# 📦 GoldSrc Server Archive

A download archive of **HLDS (Half-Life Dedicated Server)** builds and classic **Metamod plugins** for Counter-Strike 1.6 and other GoldSrc servers.

No source code lives here. These are mirrored binaries, kept so server admins can still get them after SteamCMD breaks or the original hosts disappear.

---

## 🖥️ HLDS builds

SteamCMD (`app_id 90`) is unreliable for HLDS: broken manifests, update loops, incomplete downloads. These are complete, ready-to-unpack server builds.

| Build | Download (`wget`) | Notes |
| :--- | :--- | :--- |
| **8684** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/8684/hlds_build_8684.zip` | Latest |
| **8308** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/8308/hlds_build_8308.zip` | |
| **8196** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/8196/hlds_build_8196.zip` | |
| **8177** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/8177/hlds_build_8177.zip` | |
| **7882** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/7882/hlds_build_7882.zip` | ⚠️ Last build compatible with **dproto 0.9.582** |
| **7559** | `wget https://github.com/EXORTEM/goldsrc-server-archive/releases/download/7559/hlds_build_7559.zip` | Legacy |

> Old links of the form `github.com/EXORTEM/hlds/releases/download/...` still work and redirect here.

---

## 🔌 Metamod plugins

| Plugin | Version | What it does | Download |
| :--- | :--- | :--- | :--- |
| **[Dproto](plugins/dproto/)** | 0.9.582 | Lets protocol 47 and 48 clients (Steam and non-Steam) join the same server. By Flasher. Unmaintained since 2017. | [dproto_0_9_582.zip](plugins/dproto/dproto_0_9_582.zip?raw=1) |
| **[ReAuthCheck](plugins/reauthcheck/)** | 0.1.6 | Checks and filters client auth types (Steam, SteamEmu, RevEmu, etc.) on ReHLDS. | [reauthcheck_0.1.6.zip](plugins/reauthcheck/reauthcheck_0.1.6.zip?raw=1) |

Both zips contain Linux (`.so`) and Windows (`.dll`) builds plus configs. Each plugin folder has its own README with install steps and credits.

> ℹ️ **Dproto needs HLDS build 7882 or older.** Newer engine builds are not supported by the last dproto release. On ReHLDS, use ReAuthCheck instead.

---

## ⚖️ Disclaimer

HLDS is © Valve Corporation. Dproto and ReAuthCheck belong to their original authors. This repository only mirrors publicly distributed binaries for preservation and convenience. If you are a rights holder and want something removed, open an issue.
