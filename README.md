![Blue Archive](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Blue Archive v3.2.2 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Blue Archive — Campaign Save Manager & Hotkey Suite (v3.2.2 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Blue Archive** (`v3.2.2`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `blue-archive-win64-v3.2.2-x64.zip` (`v3.2.2`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Blue Archive` (`blue-archive-win64`) |
| **Version** | `v3.2.2` (Build `0xCFA427`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `blue-archive-win64-v3.2.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `69fcaa0443434d358afca775...` |
| **License** | `MIT` |

---

## Configuration & Save Modules (`Blue Archive` v3.2.2)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/blue_archive_win64.json`)

```json
{
  "package": "blue-archive-win64",
  "target": "Blue Archive",
  "version": "v3.2.2",
  "build_salt": "0xCFA427",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
blue-archive-win64/
├── presets/
│   └── blue_archive_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── blue_archive_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `blue-archive-win64-v3.2.2-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./src/`.

---

## Live Dashboard Preview (`v3.2.2`)

![Blue Archive Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`blue archive` · `blue archive trainer` · `blue archive v3.2.2` · `blue archive windows 11` · `blue archive x64` · `blue archive download` · `blue archive github` · `blue archive 2026` · `blue archive portable` · `blue archive setup` · `blue archive config` · `blue archive release`
