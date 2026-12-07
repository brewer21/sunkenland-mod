![Sunkenland](./assets/hero.svg)

### [**⬇ Open Sunkenland (v2.2.5) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# `sunkenland-mod` — Sunkenland — Client Plugin & Configuration Pack (v2.2.5 · Windows 10/11 x64)

Modular client extension and configuration loader for **Sunkenland** (`v2.2.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`sunkenland-mod-v2.2.5-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./config/sunkenland_mod.json`)

```json
{
  "package": "sunkenland-mod",
  "target": "Sunkenland",
  "version": "v2.2.5",
  "build_salt": "0x059FAF",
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
sunkenland-mod/
├── config/
│   └── sunkenland_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── sunkenland_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`Sunkenland` v2.2.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./config/`).

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `sunkenland-mod-v2.2.5-x64.zip` (`v2.2.5`)
- **SHA-256 Checksum:** `084536806105dea7044ab7d598bd021e2a051dea1ce5e266af6ebc7b0ab86a09`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `Sunkenland`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Sunkenland` (`sunkenland-mod`) |
| **Version** | `v2.2.5` (Build `0x059FAF`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `sunkenland-mod-v2.2.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `084536806105dea7044ab7d5...` |
| **License** | `MIT` |

---

## Visual Preview & Active Controls (`v2.2.5`)

![Sunkenland Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`sunkenland` · `sunkenland mod` · `sunkenland v2.2.5` · `sunkenland windows 11` · `sunkenland x64` · `sunkenland download` · `sunkenland github` · `sunkenland 2026` · `sunkenland portable` · `sunkenland setup` · `sunkenland config` · `sunkenland release`
