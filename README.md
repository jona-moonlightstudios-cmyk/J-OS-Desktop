# J-OS Desktop

![Status](https://img.shields.io/badge/status-In%20Development-blue)
![Target Release](https://img.shields.io/badge/expected-January%202027-cyan)
![Built With](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-informational)

**J-OS** is a custom, lightweight desktop operating system shell built with pure HTML, CSS, and vanilla JavaScript—designed to run smoothly both in modern browsers and inside **QEMU** via `systemBridge.js`.

> **🚧 Development Status:** J-OS is actively under development.
> **📅 Expected Release:** **January 2027**

---

## ✨ Key Features

* **Clean Dark Frosted-Glass UI:** Rounded squircle cards, liquid-glass translucency, custom fonts, 12 built-in wallpapers (plus custom wallpaper import), 7 colour palettes, and 5 theme presets (*Liquid Obsidian*, *Ceramic Daylight*, *Cyber Neon*, *Velvet Sunset*, *Classic Matte*).
* **Customizable Desktop & Dock:** Freeform window management, snapping, Quick Panel controls, swipe gesture / 3-button navigation, and configurable **Dock Position** (`Bottom`, `Top`, `Left`, `Right`).
* **Full Desktop Settings App:** Two-pane layout with `All Settings` and `Customizations`, live search, real browser hardware/storage/network APIs, `Ctrl + I` global shortcut, Lock Screen (PIN/Pattern/Swipe) with *Everyday Brief* greeting, and JSON backup/export.
* **Built-In Performance Mode (`.perf-mode`):** Master toggle that disables heavy blur effects and live animations for smooth performance on older hardware.
* **Expanded Developer Options:** Live FPS/viewport Overlay HUD, layout bounds & z-index visualizers, real-time console/event log viewer, `localStorage` inspector, `systemBridge.js` status probe, window manager inspector, and inline self-tests.
* **Real On-Demand Update System:** Checks a remote `version.json` manifest on GitHub when online—preserving all user preferences and data in `localStorage`/`IndexedDB`.
* **Built-In Apps & Utilities:** Files, Notes, Tasks, Calculator, Calendar, Clock, Weather, Converter, SysMonitor, Focus Timer, Terminal, CodeLab, JStore, Browser, and Games—with media and creative apps on the way.

---

## 🛠️ Tech Stack

* **Frontend:** Pure HTML5, CSS3, Vanilla JavaScript (no React or external frameworks)
* **Storage:** `localStorage` & `IndexedDB` (keeps user data separate from OS code updates)
* **Target Environments:** Modern web browsers & QEMU (`systemBridge.js`)

---

## 📄 Repository

* **Project:** `J-OS-Desktop`
* **Developer:** MoonLight Studios
* **Contact:** moonlightstudios.dev5@gmail.com
