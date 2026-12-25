# J-OS Desktop

![Status](https://img.shields.io/badge/status-In%20Development-blue)
![Target Release](https://img.shields.io/badge/expected-January%202027-cyan)
![Built With](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-informational)

**J-OS** is a custom, lightweight desktop operating system shell built with pure HTML, CSS, and vanilla JavaScript—designed to run smoothly both in modern browsers and inside **QEMU** via `systemBridge.js`.
**J-OS** Stands for **Just-OS**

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

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Platform** | Any Modern Browser | QEMU (Desktop Build) |
| **OS (Host)** | Windows 10, Linux, macOS, or Android | Windows 10/11 (64-bit) or Linux |
| **CPU** | Dual-Core 2.0 GHz+ | Quad-Core 2.0 GHz+ (Virtualization / VT-x / AMD-V enabled for QEMU) |
| **RAM** | 2–3 GB | 4–6 GB+ |
| **Storage** | 5 GB free | 10 GB free (SSD recommended for faster boot & shutdown) |
| **Display** | 480p | 720p or higher |
| **Graphics (GPU)** | Integrated graphics with basic 2D/CSS support | Hardware-accelerated GPU (for smooth blur & animations) |
| **Audio** | Not required | Working speakers / headphones (for Media Player & Focus Timer) |
| **Input** | Mouse / Touch or Keyboard | Keyboard + Mouse (or Touchscreen) |
| **Internet** | Not required after installing | Required for daily use (updates, web browsing) |

### Supported Browsers (Web Mode)
* **Chrome / Edge / Brave** (latest versions)
* **Firefox / Safari** (latest versions)
* *JavaScript and `localStorage` must be enabled for saving apps, settings, and files.*

### Notes
1. A **camera and microphone** are recommended for certain apps (such as **Camera** and **Voice Recorder**), along with any optional hardware.
2. You can install **J-OS (Just-OS)** on PCs below these specifications, though performance will likely be laggy and non-responsive.
3. On older or low-end PCs, enable **`.perf-mode`** in Settings for lighter visuals and smoother responsiveness.
4. Using **J-OS (Just-OS)** in a web browser is for **testing purposes only**, as browsers do not provide a system bridge for real hardware, file system, or power controls.


---

## 📄 Repository

* **Project:** `J-OS-Desktop`
* **Developer:** MoonLight Studios
* **Contact:** moonlightstudios.dev5@gmail.com
