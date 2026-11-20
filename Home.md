!# Welcome to the Germanium Wiki!

**Germanium** is a lightweight Fabric/NeoForge addon for [Sodium](https://modrinth.com) designed to unlock extra rendering tweaks, hidden engine optimizations, and fine-grained performance settings for Minecraft. 

Built for players and modpack creators, Germanium gives you deeper control over how the game renders without sacrificing stability or compatibility.

---

## 📋 Table of Contents
1. [Features](#-features)
2. [Installation & Requirements](#-installation--requirements)
3. [Configuration Guide](#-configuration-guide)
4. [Mod Compatibility](#-mod-compatibility)
5. [Troubleshooting & FAQ](#-troubleshooting--faq)
6. [Building from Source](#-building-from-source)

---

## ✨ Features

* **Extended Video Settings:** Adds a dedicated **Germanium** tab directly inside Sodium's video settings menu (or via Mod Menu / NeoForge Config).
* **Fine-Grained Rendering Controls:** Toggle specific particle types, block entity render distances, and weather effects individually.
* **Engine & Memory Tweaks:** Exposes advanced chunk-building and vertex buffer options to reduce micro-stuttering on lower-end hardware.
* **Modpack Friendly:** Fully configurable via clean JSON/TOML files with sensible defaults out of the box.
* **Zero Bloat:** Purely client-side with minimal overhead, keeping your startup times fast.

---

## 🛠️ Installation & Requirements

### Prerequisites
Before installing Germanium, make sure you have the following installed for your respective mod loader:

* **Minecraft:** `1.21.x` *(Update with your target version)*
* **Mod Loader:** Fabric Loader `0.16.0+` or NeoForge `21.1+`
* **Required Dependencies:**
  * [Sodium](https://modrinth.com) (`0.5.2+`)
  * [Embeddium](https://modrinth.com) (`0.3.27+`)
  * [Fabric API](https://modrinth.com) *(Fabric only)*
  * [Indium(until Sodium 0.5.9)](https://modrinth.com) *(Fabric only)*

* **Optional Dependencies:**
  * [Mod Menu](https://modrinth.com) *(Recommended on Fabric for easy config access)*

### How to Install
1. Download the latest `.jar` release of **Germanium** from [GitHub Releases](https://github.com) or [Modrinth](https://modrinth.com).
2. Place the `.jar` file inside your `.minecraft/mods` folder alongside **Sodium**.
3. Launch the game and navigate to **Options > Video Settings** to access Germanium's options.

---

## ⚙️ Configuration Guide

Germanium stores its configuration file at:
```text
.minecraft/config/germanium.json
```

### Example Configuration
*(Replace these placeholder options with your actual config keys)*

```json
{
  "enable_extended_culling": true,
  "max_particle_distance": 64,
  "optimize_block_entities": true,
  "fast_weather_rendering": false,
  "chunk_update_budget": 4
}
```

### Option Breakdown

| Setting | Default | Description |
| :--- | :---: | :--- |
| `enable_extended_culling` | `true` | Aggressively skips rendering off-screen geometry to boost FPS. |
| `max_particle_distance` | `64` | Maximum distance (in blocks) at which particles are rendered. |
| `optimize_block_entities` | `true` | Reduces draw calls for distant chests, signs, and banners. |
| `fast_weather_rendering` | `false` | Simplifies rain and snow particle meshes for better performance in storms. |
| `chunk_update_budget` | `4` | Controls how many chunk meshes can upload per frame to prevent frame spikes. |

---

## 🧩 Mod Compatibility

Germanium is built to work seamlessly alongside the standard Sodium performance ecosystem.

### ✅ Compatible Mods
* **Iris Shaders:** Fully compatible *(Note: Certain aggressive culling tweaks automatically disable when a shader pack is active to prevent shadow artifacts)*.
* **Lithium & FerriteCore:** Works together without conflicts.
* **ImmediatelyFast & EntityCulling:** Safe to run alongside Germanium.
* **Reese's Sodium Options:** Automatically integrates Germanium's settings tab into the scrollable UI.

### ⚠️ Known Conflicts
* **OptiFine / OptiFabric:** Incompatible (not supported by Sodium).
* **Traben Mods:** Incompatible (It has modern syntax!)

---

## ❓ Troubleshooting & FAQ

### **Q: Does this mod need to be installed on the server?**
**A:** No. Germanium is **100% client-side**. Installing it on a dedicated server is unnecessary and will have no effect.

### **Q: My game crashed on startup with a Mixin error!**
**A:** Ensure that your **Sodium** version matches the version Germanium was built for. Outdated or bleeding-edge alpha builds of Sodium may change internal classes.

### **Q: I changed a setting and now things look invisible or flicker.**
**A:** Reset your config by deleting `.minecraft/config/germanium.json` and restarting the game, or click **Reset to Defaults** in the video settings menu.

---

## 💻 Building from Source

Want to compile Germanium yourself or contribute? Follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Germanium
   ```
2. **Build the mod using Gradle:**
   * On Linux/macOS:
     ```bash
     ./gradlew build
     ```
   * On Windows:
     ```cmd
     gradlew.bat build
     ```
3. Locate the compiled `.jar` file in `build/libs/`.

---

## 🤝 Contributing & Support

* **Found a bug?** Open an issue on our [GitHub Issue Tracker](https://github.com/jonafanho2/Germanium/issues) and include your `latest.log` or crash report.
* **Have a feature idea?** Submit a Pull Request or start a discussion in the repository!
