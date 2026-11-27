<p align="center">
  <img src="./assets/albab-app-banner.svg" alt="AlBab Student Hub: PySide6 and QML desktop app with AI chat, fourteen academic tools and local SQLite storage" width="100%">
</p>

<p align="center">
  <strong>One desktop window for AI chat, mathematics, 3D, history, geography and study tools.</strong>
</p>

<p align="center">
  <a href="https://www.python.org/downloads/"><img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-00ffcc?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://doc.qt.io/qtforpython/"><img alt="PySide6" src="https://img.shields.io/badge/UI-PySide6%20QML-28c840?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://www.sqlite.org/"><img alt="SQLite WAL" src="https://img.shields.io/badge/storage-SQLite%20WAL-febc2e?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://aistudio.google.com/apikey"><img alt="Gemini API" src="https://img.shields.io/badge/AI-Gemini-ff5f57?style=for-the-badge&labelColor=0d1117"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-ff2e88?style=for-the-badge&labelColor=0d1117"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> •
  <a href="#why-it-works-offline-first">Why offline-first</a> •
  <a href="#getting-started">Getting started</a> •
  <a href="#usage">Usage</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#behavior-and-data-notes">Behavior</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#development">Development</a> •
  <a href="#license">License</a>
</p>

---

**AlBab Student Hub** is a cross-platform desktop application built with Python and Qt (PySide6 / QML). It combines a Gemini-powered or OpenCode CLI chat assistant with 14 academic tools, multi-account profiles, a light/dark theme and an offline-first SQLite data layer.

<p align="center">
  <img src="./assets/albab-app-demo.svg" alt="Demo: developer launch, provider rotation, page shortcuts, pinned session and local persistence" width="900">
</p>

<details>
<summary><strong>Text transcript</strong></summary>

```text
$ python main.py --dev
provider: Gemini | 3 keys loaded, rotation enabled
Ctrl+1 chat | Ctrl+2 tools | Ctrl+3 mind maps | Ctrl+4 settings
session pinned; messages persisted in ./data-dev/app.db
Tool: Equation Solver -> result exported with Ctrl+E
theme: dark | offline-first state ready
```

</details>

## What it does

- **AI chat** — Google Gemini with function calling (math, code, file handling and system tools), or an OpenCode CLI terminal provider. Sessions are persistent and pinnable.
- **14 academic tools** — Calculator, Equation Solver, Graph Plotter, Formula Library, Linear Algebra, Graph Algorithms, Statistics, Geometry, 3D Creator, Timeline, Source Analyzer, Coordinates, Demographics and AI-powered Mind Maps.
- **AI mind maps** — generate visual mind maps from a document or text with Gemini or Groq, with a local TF-IDF fallback when no API key is configured.
- **Profiles and authentication** — multi-account email login with faculty context, remembered across sessions.
- **Theme and navigation** — native Qt Quick UI with light/dark modes and keyboard-first page switching.
- **Local persistence** — SQLite in WAL mode, with JSON migration for legacy settings and users.
- **One-file build** — a Windows PowerShell script produces a standalone `AlBab.exe` with PyInstaller.

## Why offline-first

Chat history, tool state and app settings live in a local SQLite database. AI requests still need connectivity or a configured local provider, but the rest of the workspace remains available offline. Data never leaves the machine except through the provider you explicitly configure.

| Layer | Technology |
| --- | --- |
| Language | Python 3.10+ |
| UI | PySide6 (Qt Quick / QML) |
| AI | Google Gemini, Groq (mind maps), OpenCode CLI |
| Math and data | NumPy, Matplotlib, SymPy, SciPy via backend modules |
| 3D | trimesh |
| Geo | geopandas, cartopy, shapely |
| Documents | PyPDF2 |
| Storage | SQLite in WAL mode |
| Build | PyInstaller one-file Windows EXE |

## Screenshots

| AI Chat session library | Tools grid |
| --- | --- |
| ![AI Chat](screenshots/ai-chat.png) | ![Tools](screenshots/tools.png) |

## Getting started

### Prerequisites

- Python 3.10 or newer
- Optional: `opencode` installed and on `PATH` when using the OpenCode chat provider
- Optional: a Gemini API key for AI features

### Setup

```bash
git clone https://github.com/SaadEddine-ware/AlBab-app.git
cd AlBab-app

python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux

python -m pip install -r requirements.txt
python main.py
```

### Developer mode

```bash
python main.py --dev
# Windows PowerShell alternative:
./dev.ps1
```

Developer mode stores data in `./data-dev/`, appends `[DEV]` to the window title and keeps personal data untouched.

### Standalone Windows executable

```powershell
./build_app.ps1
```

PyInstaller produces a single `AlBab.exe`, copies it to the Desktop and creates an `AlBab.lnk` shortcut. The EXE has no runtime Python dependencies.

## Usage

| Shortcut | Action |
| --- | --- |
| `Ctrl+1` to `Ctrl+4` | Switch between chat, tools and the other main pages |
| `Ctrl+N` | New item in the current page |
| `Ctrl+W` | Close or stop the current action |
| `Ctrl+E` | Export the current session to Markdown |
| `Ctrl+/` | About dialog |

Typical flow: choose a provider in Settings, start a chat session, pin the ones you want to keep, then open a tool page for calculations or visual work. Sessions, messages and tool histories are saved locally.

## Configuration

All settings are managed from the Settings page and stored in SQLite.

| Setting | Where | Purpose |
| --- | --- | --- |
| Gemini API keys | Settings, API keys | A list of keys with automatic rotation and fail-over |
| LLM provider | Settings, AI provider | `Gemini` for chat and function calling, or `OpenCode` for terminal chat |
| Theme | Settings, Appearance | Light or dark mode, applied live |
| Profile | Settings, Profile | First name, last name, email and faculty shared with the AI as context |

The Mind Map tool also accepts a `GROQ_API_KEY` environment variable as an alternative to Gemini.

## Behavior and data notes

- Production data is stored in `~/.albab/app.db`; developer mode uses `./data-dev/app.db`.
- SQLite runs with WAL mode and foreign keys enabled. Legacy JSON files are migrated on first run.
- `Ctrl+E` exports the active session to Markdown.
- With no API key, the Mind Map tool uses its local TF-IDF fallback; Gemini chat still needs a key or the OpenCode provider.
- The OpenCode provider starts `opencode` as a child process from the working directory of the current mode.

## Troubleshooting

<details>
<summary><strong>AI features report missing credentials</strong></summary>

Add a Gemini API key under Settings, API keys, or install `opencode` and switch the provider to OpenCode. For mind maps only, set `GROQ_API_KEY` or rely on the local fallback.

</details>

<details>
<summary><strong>OpenCode provider cannot start</strong></summary>

Verify that `opencode` is on `PATH` (`opencode --version` in the same terminal used to launch AlBab), then restart the app so the backend picks up the environment.

</details>

<details>
<summary><strong>Qt warnings when running tests</strong></summary>

`test_app.py` loads the full QML UI offscreen and prints every Qt warning it emits. Missing images or unresolved QML bindings show up there before the app is launched normally.

</details>

<details>
<summary><strong>Build script fails to produce the EXE</strong></summary>

Run `./build_app.ps1` from a PowerShell session in the repository root with dependencies installed. The script uses PyInstaller and writes `AlBab.exe` to the Desktop.

</details>

## Development

```bash
python test_app.py                       # QML smoke test, offscreen load + warning scan
python tests/test_core.py                # Core backend logic
python tests/test_user_manager.py        # Auth and profiles
python tests/test_opencode.py            # OpenCode integration
python tests/test_all_features.py        # Feature-level integration
```

`test_app.py` loads the full QML application offscreen and reports Qt engine warnings. The other suites are plain Python scripts; no test runner configuration is required.

Project structure:

```text
main.py                     Entry point and backend wiring
dev.ps1                     Developer-mode launcher
build_app.ps1               PyInstaller one-file Windows build
requirements.txt            Python dependencies
core/                       Backend logic: database, chat, Gemini, mind maps, keys, math, geo
ui/                         QML front end: main window, sidebar, chat pages, tool pages
windows/                    Window and backend adapters
assets/                     Icons and branding
tests/                      Python test suites
test_app.py                 QML smoke test
```

## CI

No GitHub Actions workflow is present in this repository. Use the test scripts above locally.

## Roadmap ideas

- Installer wizard (existing `installer_payload` / `source_installer` groundwork)
- More language and localisation coverage
- Cloud sync of profiles and chat history

## License

MIT. See [LICENSE](LICENSE), Copyright (c) 2026 SaadEddine-ware.
