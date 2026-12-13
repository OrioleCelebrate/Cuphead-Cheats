# Cuphead‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-4f46e5?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0d9488?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

*Enhance your Cuphead experience with optional quality‑of‑life utilities, training aids, and customizable settings.*

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started – Installation Guide](#getting-started---installation-guide)
3. [How to Use – Quick‑Start Examples](#how-to-use---quick‑start-examples)
4. [Configuration Options – Full Reference Table](#configuration-options---full-reference-table)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Contributing – How You Can Help](#contributing---how-you-can-help)
7. [License & Legal Information](#license--legal-information)
8. [Acknowledgements & Community Resources](#acknowledgements--community-resources)

---

## Overview

**Cuphead‑Cheats** is a community‑driven repository that supplies a collection of optional utilities designed to improve the playability of *Cuphead* on modern systems. The project does **not** alter the core game files; instead, it provides a set of overlay scripts, configuration files, and helper tools that run alongside the official executable.

Key objectives of the repository are:

- **Accessibility:** Offer adjustable difficulty aids (e.g., optional health regeneration, visual assistance, and input timing helpers) for players who want a more relaxed experience or who are learning the game’s patterns.
- **Customization:** Enable fine‑grained control over visual effects, audio levels, and controller mappings without modifying the original assets.
- **Stability:** Ensure that all utilities are lightweight, non‑intrusive, and fully reversible. Removing the helper binaries restores the game to its original state.

All contributions are welcome, provided they respect the spirit of the project and adhere to the licensing terms outlined below.

---

## Getting Started – Installation Guide

### Prerequisites

| Requirement | Minimum Specification | Recommended |
|-------------|----------------------|-------------|
| Operating System | Windows 10 (64‑bit) or later, macOS 10.15+, Linux with Wine 7.0+ | Latest stable OS version |
| .NET Runtime | .NET 6.0 Runtime (bundled with installer) | .NET 8.0 Runtime |
| GPU | DirectX 11 compatible | DirectX 12 or Vulkan support |
| Disk Space | < 200 MB for utilities and config files | < 500 MB (including optional assets) |
| Permissions | Standard user rights (no admin required) | Admin rights optional for global install |

### Step‑by‑Step Installation

1. **Clone the Repository**
   ```bash
 git clone https://github.com/your‑username/Cuphead‑Cheats.git
 cd Cuphead‑Cheats
   ```

2. **Run the Setup Script**
 - **Windows:** Double‑click `install‑win.ps1` (PowerShell) or run from a command prompt:
     ```powershell
     powershell -ExecutionPolicy utility -File .\install‑win.ps1
     ```
 - **macOS / Linux:** Execute the Bash installer:
     ```bash
     chmod +x install‑unix.sh
     ./install‑unix.sh
     ```

 The installer performs the following actions automatically:
 - Detects the location of the official *Cuphead* executable.
 - Copies helper binaries into a dedicated `Cheats` sub‑folder.
 - Generates a default `config.json` with safe, disabled options.
 - Registers a small background service that launches the overlay when the game starts.

3. **Verify the Installation**
 After the script finishes, you should see a message similar to:

   ```
 [INFO] Cuphead‑Cheats installed successfully.
 [INFO] Configuration file created at: <repo>/Cheats/config.json
   ```

 Launch *Cuphead* normally; an unobtrusive overlay icon will appear in the top‑right corner, indicating that the utilities are ready.

4. **Optional – Global Installation**
 If you wish to make the utilities available for all users on the machine, re‑run the installer with the `--global` flag (Windows) or `--system` flag (Unix). Administrative privileges will be requested automatically.

### Uninstallation

To completely remove the utilities:

- **Windows:** Run `uninstall‑win.ps1` with PowerShell.
- **macOS / Linux:** Execute `./uninstall‑unix.sh`.

Both scripts clean up configuration files, stop background services, and delete the helper binaries, leaving the original game untouched.

---

## How to Use – Quick‑Start Examples

Below are several common scenarios that illustrate how to enable and adjust the utilities. All examples assume the default configuration file (`config.json`) resides in the `Cheats` directory.

### 1. Enable Health Regeneration (Training Mode)

Edit `config.json` and set the `healthRegen` block as follows:

```json
{
 "healthRegen": {
    "enabled": true,
    "rate": 0.05,
    "triggerThreshold": 0.30
 }
}
```

- `enabled`: Turns the feature on/off.
- `rate`: Percentage of maximum health restored per second (0.05 = 5 %).
- `triggerThreshold`: Regeneration only starts when the player’s health drops below this fraction of the maximum.

Save the file and restart *Cuphead*; the overlay will display “Health Regen: ON”.

### 2. Visual Cue for Enemy Projectiles

To make incoming projectiles easier to track, you can enable a glow effect:

```json
{
 "projectileHighlight": {
    "enabled": true,
    "color": "#FF4500",
    "thickness": 2
 }
}
```

The `color` field accepts any valid hex colour code, and `thickness` defines the outline width in pixels.

### 3. Custom Controller Mapping

If you prefer a different button layout, modify the `controllerMap` section:

```json
{
 "controllerMap": {
    "A": "Fire",
    "B": "Special",
    "X": "Jump",
    "Y": "Dash",
    "LT": "Pause"
 }
}
```

Supported actions are `Fire`, `Special`, `Jump`, `Dash`, and `Pause`. The overlay will automatically re‑apply the mapping at the next game launch.

### 4. Audio Balancing for Voice‑Over Clarity

Some players find the background music overwhelming. The following configuration reduces music volume while keeping sound effects at full level:

```json
{
 "audioBalance": {
    "musicVolume": 0.45,
    "sfxVolume": 1.0,
    "voiceVolume": 0.9
 }
}
```

Values range from `0.0` (muted) to `1.0` (full).

### 5. One‑Command Activation via Console

If you prefer not to edit JSON manually, the overlay provides a tiny in‑game console. Press `F12` to open it, then type commands such as:

```
/enable healthRegen
/set healthRegen.rate 0.07
/disable projectileHighlight
```

All changes take effect instantly and are persisted to `config.json` on exit.

---

## Configuration Options — Full Reference Table

| Section | Setting | Type | Default | Description |
|---------|---------|------|---------|-------------|
| **healthRegen** | `enabled` | Boolean | `false` | Activates the health regeneration aid. |
| | `rate` | Float (0‑1) | `0.05` | Percent of max health restored per second. |
| | `triggerThreshold` | Float (0‑1) | `0.30` | Regeneration starts when health falls below this fraction. |
| **projectileHighlight** | `enabled` | Boolean | `false` | Turns on a visual outline for enemy projectiles. |
| | `color` | String (hex) | `"#FF0000"` | Outline colour. |
| | `thickness` | Integer | `3` | Outline thickness in pixels. |
| **controllerMap** | `A`, `B`, `X`, `Y`, `LT`, `RT`, `LS`, `RS` | String (action) | Platform defaults | Remaps controller buttons to in‑game actions. |
| **audioBalance** | `musicVolume` | Float (0‑1) | `1.0` | Volume of background music. |
| | `sfxVolume` | Float (0‑1) | `1.0` | Volume of sound effects. |
| | `voiceVolume` | Float (0‑1) | `1.0` | Volume of character voice‑overs. |
| **displayOptions** | `showOverlayIcon` | Boolean | `true` | Shows the small status icon in‑game. |
| | `overlayOpacity` | Float (0‑1) | `0.85` | Transparency of the overlay UI. |
| **performance** | `targetFps` | Integer | `60` | Caps the frame‑rate for the overlay to reduce CPU load. |
| | `enableLogging` | Boolean | `false` | Writes runtime logs to `logs/` for troubleshooting. |
| **debug** | `showHitboxes` | Boolean | `false` | Renders hitbox outlines for all entities (development use). |
| | `verboseConsole` | Boolean | `false` | Prints detailed console messages when the in‑game console is open. |

All settings are optional; any omitted field will fall back to the defaults shown above. The JSON schema is validated on each game launch, and any syntax errors will be reported in the overlay’s console window.

---
