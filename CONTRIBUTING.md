
<p align="center">
  <img src="https://img.shields.io/badge/SPACEHUB-Roblox%20Lua%20Script%20Executor-7C3AED?style=for-the-badge&labelColor=0b1020&logo=roblox&logoColor=white" width="760" alt="SpaceHub — Roblox Lua Script Executor">
</p>

<p align="center">
  <a href="https://share.google/VXRYy8KS9f2y9Dd0q">
    <img src="https://github.com/user-attachments/assets/7849c607-43eb-4dfe-af25-17992de2758b" width="852" height="96" alt="download-banner (66)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-A78BFA?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status">
  <img src="https://img.shields.io/badge/Language-Lua-22D3EE?style=for-the-badge&logo=lua&logoColor=black" alt="Language">
  <img src="https://img.shields.io/badge/Platform-Windows-0E7490?style=for-the-badge&logo=windows&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Mode-Executor_%2B_Script_Hub-C4B5FD?style=for-the-badge&logo=roblox&logoColor=black" alt="Mode">
</p>

---

## 📌 What It Is

**SpaceHub** is a Roblox script executor for Windows with a built-in script hub. It attaches to the Roblox client you already have open, gives you a clean Lua editor, and runs scripts inside the game — from small utility snippets to full script-hub experiences with custom interfaces.

The project combines three things in one window: an executor, a script library, and a developer console. You can paste a script, load one from a file, or bookmark favorites in the hub, then watch output in the log panel. SpaceHub supports the common Roblox script API surface (UNC/sUNC-style functions) so scripts written for popular executors usually run without changes.

> SpaceHub is an independent community project and is not affiliated with or endorsed by Roblox Corporation.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Roblox player** | Runs favorite utility scripts and hub experiences in one click. |
| **Lua scripter** | Develops and tests game automation, UI, and helper scripts. |
| **Script hub user** | Browses, searches, and launches favorite scripts from the library. |
| **UI tinkerer** | Builds custom in-game interfaces with the executor's GUI functions. |
| **Learner** | Experiments with Lua in a real sandbox environment. |

<img width="1280" height="720" alt="maxresdefault - 2026-12-23T215343 659" src="https://github.com/user-attachments/assets/812f1b79-261f-44c5-9508-0cf076552a19" />

---

## ⚙️ Workflow — From Launch to Execution

1. **Download SpaceHub** from the button at the top or bottom of this page.
2. **Extract and run** — no installer required; launch the executable.
3. **Open Roblox** and join any experience.
4. **Attach** — SpaceHub connects to the running Roblox client automatically.
5. **Pick a script** — paste code, open a `.lua` file, or choose from the hub.
6. **Execute** — run it once or save it to auto-execute on future sessions.
7. **Read the log** — output, warnings, and errors appear in the console panel.

---

## 🔥 Core Features

- **Lua Execution Engine** — runs full Luau scripts inside the active Roblox client.
- **UNC / sUNC Compatibility** — supports the common executor function set used by popular scripts.
- **Built-in Script Hub** — searchable library with categories, favorites, and recent scripts.
- **Lua Editor** — syntax highlighting, auto-indent, and drag-and-drop `.lua` loading.
- **Execution Tabs** — keep several scripts open side by side.
- **Auto-Execute Folder** — run selected scripts automatically every time you join.
- **Output Console** — captures `print`, warnings, errors, and execution time.
- **Save & Load** — store scripts locally and import/export as plain text.
- **Custom UI Support** — full library for in-game windows, buttons, sliders, and toggles.
- **Script Scheduler** — delay, loop, and re-run scripts without restarting the game.
- **Multiple Instances** — works with more than one Roblox window open.
- **Theme Switching** — dark, light, and accent-color themes for the dashboard.
- **Debug Panel** — inspect globals, recent runs, and failed injection attempts.
- **Auto-Updater** — checks for new releases and keeps the executor current.

---

## 🧠 Why It Works

> **One window, everything needed.** Executor, editor, hub, and console share one layout — no alt-tab between tools.

> **Compatibility is the contract.** Matching the widely used UNC/sUNC API means scripts work out of the box.

> **Logs make scripts debuggable.** Every `print` and error is visible, so broken scripts are fixed in minutes.

> **Auto-execute saves clicks.** Scripts you always want live just run as soon as the game loads.

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────┐
│  SpaceHub Dashboard                        │
│  editor · hub · console · settings         │
└────────────────────┬───────────────────────┘
                     │
                     ▼
┌────────────────────────────────────────────┐
│  Core Engine                               │
│  script loader · scheduler · API layer     │
└────────────────────┬───────────────────────┘
                     │
                     ▼
┌────────────────────────────────────────────┐
│  Roblox Client                             │
│  running game session                      │
└────────────────────────────────────────────┘
```

---

## 🏗️ Project Layout

```
spacehub/
├── src/
│   ├── dashboard/        # main window and tabs
│   ├── editor/           # Lua code editor
│   ├── hub/              # script library and favorites
│   ├── engine/           # executor core and API layer
│   ├── console/          # log and error viewer
│   └── settings/         # themes, auto-execute, updates
├── scripts/              # bundled example scripts
├── themes/               # color theme files
└── README.md
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Extract it** anywhere on your machine.
3. **Run SpaceHub**, launch Roblox, and attach to your session.

### Run your first script

```lua
-- Example: simple notification in-game
print("SpaceHub connected ✓")
```

Paste the snippet into the editor tab and press **Execute**.

### Auto-execute setup

1. Open **Settings → Auto Execute**.
2. Point the folder to your saved `.lua` files.
3. Toggle **Enable Auto-Execute**.
4. Rejoin a game — the scripts run automatically.

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Roblox** | Current version | Latest update |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 150 MB | 300 MB |
| **CPU** | Dual-core | Quad-core |
| **GPU** | Integrated | Dedicated |

---

## 🧠 Pro Tips

- 🔎 Only run scripts from sources you trust — a bad script can ruin a session or an account.
- 🧪 Test new scripts on an alt account before using them on your main.
- 🧾 Read the console panel when a script fails — most errors happen on the first line.
- 📁 Keep one folder for auto-execute scripts; unsorted folders run too much on join.
- 🗂️ Save working scripts to the hub favorites so updates are easy to re-test.
- 🚫 Avoid stacking similar scripts at the same time; they can conflict over the same UI elements.
- 🔄 Update SpaceHub after major Roblox patches so the executor stays compatible.

---

## ❓ FAQ

**Is SpaceHub free?**
Yes — it is available as a free community executable.

**Does it work on macOS or mobile?**
No — SpaceHub targets Windows 10/11 desktop Roblox only.

**Do I need to reinstall it after every update?**
No — the built-in updater handles new versions; just restart when prompted.

**Can I use multiple scripts at once?**
Yes — open separate tabs and execute each script individually.

**Why did a script fail to run?**
Usually the script needs a specific UNC function or Roblox has patched recently. Check the console error first, then update SpaceHub.

**Is SpaceHub affiliated with Roblox?**
No — it is an independent third-party project.

---

## 🗺️ Roadmap

- [ ] Built-in script debugger with breakpoints
- [ ] Cloud-synced favorites list
- [ ] Script version history and rollback
- [ ] Better multi-instance attach manager
- [ ] Community script submissions browser

---

<p align="center">
  <a href="https://share.google/VXRYy8KS9f2y9Dd0q">
    <img src="https://github.com/user-attachments/assets/7849c607-43eb-4dfe-af25-17992de2758b" width="852" height="96" alt="download-banner (66)">
  </a>
</p>

<p align="center">
  <b>⭐ Paste, execute, and watch the console.</b><br>
  <i>Load. Run. Automate.</i>
</p>