<div align="center">

# EXIFTOOL FORENSIC STUDIO

### Read-only digital-forensics metadata workbench for Windows and Kali Linux

![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0B1F10?style=flat-square&labelColor=080D0A&color=39FF14)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Debian%20%7C%20Ubuntu-0B1F10?style=flat-square&labelColor=080D0A&color=39FF14)
![GUI](https://img.shields.io/badge/GUI-PySide6%20(Qt)-0B1F10?style=flat-square&labelColor=080D0A&color=39FF14)
![Engine](https://img.shields.io/badge/engine-ExifTool-0B1F10?style=flat-square&labelColor=080D0A&color=39FF14)

**By Rajatava Ghosh aka Raxed Ontto**

[GitHub @RaxingR](https://github.com/RaxingR) · [LinkedIn](https://www.linkedin.com/in/rajatava-ghosh-265aa6316/) · [Downloads](https://github.com/RaxingR/Forensic_Studio/releases/tag/Downloads)

</div>

---

**Contents:** [About](#about) · [Which download do I need?](#which-download-do-i-need) · [Features](#features) · [Install on Kali Linux](#install-on-kali-linux) · [Install on Windows](#install-on-windows) · [Where your data lives](#where-your-data-lives) · [Troubleshooting](#troubleshooting) · [Development](#development) · [Limitations](#limitations-and-forensic-disclaimer) · [Credits](#credits) · [Special thanks](#special-thanks)

## About

**ExifTool Forensic Studio** turns raw [ExifTool](https://exiftool.org) output into something an analyst can actually work with:
organised metadata, GPS and timestamp review, evidence hashing, batch processing and forensic-style reports, all in a dark
black and neon-green **desktop application**. It is a graphical program: you launch it from the Start menu / Kali application
menu and use it with the mouse. No terminal is needed to run it once it is installed.

It is a personal cybersecurity project by **Rajatava Ghosh aka Raxed Ontto**.

| Principle | In practice |
|---|---|
| **Read-only** | Evidence is only opened for reading. ExifTool is never asked to write, overwrite or delete. Exports refuse to overwrite a loaded evidence file. |
| **No invented data** | Missing metadata shows as *not present*. GPS is never guessed. Nothing is simulated. |
| **No overclaiming** | Metadata is treated as a claim. The app and every report state that it does not prove authenticity. |
| **Untrusted input** | Control characters, terminal escape sequences and Unicode direction overrides in metadata are shown as visible escapes; HTML reports are escaped; CSV cells are protected against formula injection. |
| **Responsive** | Hashing, ExifTool runs and batches run on background workers, so the window never freezes. |
| **Safe execution** | `subprocess` with argument lists only (never `shell=True`). |
| **Offline** | Files are never uploaded. A map link opens your browser only after you confirm. |

## Which download do I need?

All files are on the **[Releases → Downloads](https://github.com/RaxingR/Forensic_Studio/releases/tag/Downloads)** page.
Every version is the same application, packaged for different needs.

| File | For | What it is |
|---|---|---|
| `exiftool-forensic-studio_1.0.0_amd64.deb` | **Kali / Debian / Ubuntu — recommended** | A normal Linux installer. One command installs the app, its libraries and ExifTool, and adds a menu entry. |
| `exiftool-forensic-studio-kali-1.0.0-source.zip` | Kali / Debian / Ubuntu | Source code plus `install.sh`. Use it to read or edit the code, or if you prefer a per-user install. |
| `ExifTool_Forensic_Studio-1.0.0-x86_64.AppImage` | Any 64-bit Linux | A single portable file. Runs without installing; no menu entry. |
| `EXIFTOOL_FORENSIC_STUDIO_Windows.zip` | Windows 10/11 x64 | Project source, ExifTool folder and a one-click `build_windows.bat` that builds the `.exe` on your PC. |

> The Linux packages are built for **64-bit Intel/AMD** (`x86_64` / `amd64`), which is what a Kali VM on a Windows PC uses.

**Optional: verify a download.** Each file's SHA-256 is shown on the release page. In Linux run
`sha256sum <file>`; in Windows PowerShell run `Get-FileHash <file>`, and compare the values.

## Features

| Page | Highlights |
|---|---|
| **Dashboard** | ExifTool engine status and version, files analysed this session, last file and its SHA-256, recent activity, quick actions |
| **Metadata Explorer** | Full extraction (`exiftool -json -G1 -a -u -s`); tags grouped into EXIF, GPS, IPTC, XMP, MakerNotes, ICC Profile, File System, Camera, Image and Software information; live search, category filter, copy values, export JSON / CSV / TXT; drag and drop; multi-file |
| **Image Forensics** | Preview (or embedded thumbnail for RAW/HEIC), dimensions, camera, lens, exposure, capture time, editing metadata, thumbnail info, neutral "indicators (not proof)" |
| **Video / Audio / Document Metadata** | Codec, duration, frame rate, bitrate, ID3 / Vorbis tags, PDF and Office author, producer, revision and dates |
| **GPS & Location** | Decimal and DMS coordinates, altitude, direction, GPS time, copy coordinates / link / `geo:` URI, open in OpenStreetMap (asks first) |
| **Camera Information** | Body, lens, serial numbers, exposure settings, MakerNotes |
| **Timestamp Investigation** | DateTimeOriginal, CreateDate, ModifyDate, file-system times and GPS time side by side with timezone and neutral findings |
| **Hash & Integrity** | Streaming SHA-256, SHA-1 and MD5; compare two files; verify against a known hash; export an integrity report |
| **Batch Analysis** | Files or whole folders (optionally recursive), progress, cancel, per-file status, combined JSON / CSV and individual reports |
| **Report Generator** | Analyst name, case ID, notes, limitations; TXT / CSV / JSON / HTML / PDF with live preview |
| **Analysis History** | Local SQLite log (summaries only), search, re-analyse, export |
| **Settings / About** | ExifTool path, hashing limits, report folder, privacy options, credits and forensic limitations |

<details>
<summary><b>Keyboard shortcuts</b></summary>

**Linux**

| Keys | Action |
|---|---|
| `Ctrl+O` | Open files |
| `Ctrl+Shift+O` | Open folder |
| `Ctrl+Q` | Quit |

**Windows**

| Keys | Action |
|---|---|
| `Ctrl+O` | Open file |
| `Ctrl+Shift+O` | Add folder to batch |
| `F5` | Re-analyse current file |
| `Ctrl+F` | Search tags |
| `Ctrl+E` | Reports |
| `Ctrl+Shift+C` | Copy SHA-256 |
| `Ctrl+T` | Toggle theme |
| `Ctrl+,` | Settings |
| `Ctrl+1…9`, `Alt+1…4` | Jump to pages |
| `F1` | Help |
| `Ctrl+Q` | Quit |
</details>

---

## Install on Kali Linux

Pick **one** of the three options. Option A is the easiest.

### Option A — `.deb` package (recommended)

1. **Get the file into Kali.** Download `exiftool-forensic-studio_1.0.0_amd64.deb` from the
   [Downloads release](https://github.com/RaxingR/Forensic_Studio/releases/tag/Downloads) inside Kali, or copy it in through
   drag and drop or a VMware shared folder. These steps assume it is in `~/Downloads`.

   Downloading from the terminal also works:

   ```bash
   cd ~/Downloads
   wget https://github.com/RaxingR/Forensic_Studio/releases/download/Downloads/exiftool-forensic-studio_1.0.0_amd64.deb
   ```

2. **Open a terminal in that folder:**

   ```bash
   cd ~/Downloads
   ```

3. **Update the package list:**

   ```bash
   sudo apt update
   ```

4. **Install** (this also installs ExifTool and the Qt libraries the app needs):

   ```bash
   sudo apt install ./exiftool-forensic-studio_1.0.0_amd64.deb
   ```

   > Use `apt install ./file.deb` rather than `dpkg -i`, so missing dependencies are installed automatically.

5. **Start the app.** Open the Kali menu and search **ExifTool Forensic Studio** (also under *System* / *Security*).
   If it is not listed yet, log out and back in. Click it, then drag files into the window.

**Remove it later:**

```bash
sudo apt remove exiftool-forensic-studio
```

### Option B — source `.zip` and `install.sh`

Installs for your user only (no `sudo` except for `apt` packages). Needs internet for PySide6 (about 100 MB) and takes a few minutes.

```bash
unzip exiftool-forensic-studio-kali-1.0.0-source.zip
cd exiftool-forensic-studio
chmod +x install.sh uninstall.sh
./install.sh
```

Answer `y` when it offers to install missing packages. When it finishes, open the menu and search **ExifTool Forensic Studio**.

| Option | Meaning |
|---|---|
| `./install.sh --yes` | Non-interactive: answer yes to every prompt |
| `./install.sh --no-apt` | Never call `apt` (you must already have ExifTool and the Qt libraries) |
| `sudo ./install.sh --system` | System-wide install into `/opt` and `/usr/local/bin` |

**Remove it later:**

```bash
./uninstall.sh                 # removes the app, launcher, icons and menu entry
./uninstall.sh --purge-data    # also deletes settings, history and logs
```

Your reports (`~/ExifTool-Forensic-Reports`) and the files you analysed are **never** deleted.

**Run from source without installing:**

```bash
sudo apt install libimage-exiftool-perl python3-venv
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

### Option C — AppImage (portable)

```bash
sudo apt install libimage-exiftool-perl        # ExifTool is not bundled
chmod +x ExifTool_Forensic_Studio-1.0.0-x86_64.AppImage
./ExifTool_Forensic_Studio-1.0.0-x86_64.AppImage
```

You can also double-click the file after marking it executable. The AppImage does **not** add a menu entry.
If it will not start, add `--appimage-extract-and-run` to the end of the command.

> Windows removes the "executable" flag from downloaded files, so always run `chmod +x` on the AppImage after copying it to Linux.

### Check that ExifTool works (Linux)

```bash
exiftool -ver
```

If this prints a version number, the engine is ready. The Dashboard also shows the status.

---

## Install on Windows

The Windows download is the **project source with a one-click build script**. The script builds the program on your own PC, so
the result is a normal windowed `.exe` with no console window.

**You need:** Windows 10/11 x64 · **64-bit Python 3.11–3.13** ([python.org](https://www.python.org/downloads/); tick
*Add python.exe to PATH* during setup) · ExifTool for Windows (**`exiftool.exe` and the `exiftool_files` folder**).
ExifTool is included in the zip as the `exiftool-13.65_64` folder.

### Step by step

1. **Download and extract** `EXIFTOOL_FORENSIC_STUDIO_Windows.zip` from the
   [Downloads release](https://github.com/RaxingR/Forensic_Studio/releases/tag/Downloads), for example to `C:\Tools\EXIFTOOL_FORENSIC_STUDIO`.
2. **Locate `exiftool.exe`.** Open the extracted folder and go into `exiftool-13.65_64`. It must contain **both**
   `exiftool.exe` and the `exiftool_files` folder. Keep them together.
   If you downloaded ExifTool yourself and the program is named `exiftool(-k).exe`, rename it to `exiftool.exe`.
3. **Open Command Prompt in the project folder.** In File Explorer, click the address bar, type `cmd` and press Enter.
4. **Build:**

   ```bat
   build_windows.bat
   :: or, if ExifTool lives elsewhere:
   build_windows.bat "D:\tools\exiftool-13.65_64"
   :: or, to use the ExifTool folder that came inside the zip:
   build_windows.bat "%CD%\exiftool-13.65_64"
   ```

   The script checks Python, installs the dependencies in a local `.venv`, checks ExifTool, removes stale `build` and `dist`
   folders, builds with PyInstaller (onedir, windowed), copies `exiftool.exe` and `exiftool_files`, verifies the result
   (including `exiftool.exe -ver`) and prints the final location.

5. **Launch** the program by double-clicking:

   ```
   dist/
   └── ExifToolForensicStudio/
       ├── ExifToolForensicStudio.exe     <- double-click this
       ├── exiftool.exe
       ├── exiftool_files/
       └── _internal/
   ```

> **Launch only `dist\ExifToolForensicStudio\ExifToolForensicStudio.exe`.** Never run anything from `build`, and never move the
> exe out of its folder: `_internal` and `exiftool_files` must stay beside it. To use it elsewhere, copy the whole
> `ExifToolForensicStudio` folder.

**Run from source (developers):** double-click `run_from_source.bat`, or run `python main.py` inside the virtual environment.

**ExifTool lookup order (Windows):** the path in Settings → next to the application → `C:\Users\PC\Desktop\exiftool-13.65_64` →
`EXIFTOOL_PATH` → `PATH`.

---

## Where your data lives

| What | Linux | Windows |
|---|---|---|
| Settings | `~/.config/exiftool-forensic-studio/settings.json` | `%LOCALAPPDATA%\ExifToolForensicStudio` |
| History database | `~/.local/share/exiftool-forensic-studio/history.db` | `%LOCALAPPDATA%\ExifToolForensicStudio` |
| Logs | `~/.local/share/exiftool-forensic-studio/logs/app.log` | `%LOCALAPPDATA%\ExifToolForensicStudio\logs` |
| Reports (default) | `~/ExifTool-Forensic-Reports/` | export folder set in Settings |

On Linux the history file stores summaries only (name, size, hash, tag count), never metadata values, and the logs record error
types and file names only. Settings and history files are private (mode 600); reports are never overwritten.

## Troubleshooting

<details>
<summary><b>Linux: "Could not load the Qt platform plugin 'xcb'" or the window does not open</b></summary>

Install the Qt runtime libraries:

```bash
sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-xinerama0 libgl1 libegl1
```

The `.deb` installs these automatically. This message mostly appears with the AppImage or a manual install.
</details>

<details>
<summary><b>Linux: the menu entry is missing</b></summary>

Log out and back in, or run `update-desktop-database ~/.local/share/applications`. You can always start the app from a terminal with
`exiftool-forensic-studio` (for the per-user install, the launcher is `~/.local/bin/exiftool-forensic-studio`).
</details>

<details>
<summary><b>Linux: "ExifTool not found"</b></summary>

```bash
sudo apt update
sudo apt install libimage-exiftool-perl
exiftool -ver
```

You can also point the app to a custom `exiftool` in **Settings → Test ExifTool**.
</details>

<details>
<summary><b>Linux: the AppImage will not start</b></summary>

- Run `chmod +x` on the file first.
- If FUSE is missing, run it with `./ExifTool_Forensic_Studio-1.0.0-x86_64.AppImage --appimage-extract-and-run`.
- Make sure ExifTool is installed (`sudo apt install libimage-exiftool-perl`); the AppImage does not bundle it.
</details>

<details>
<summary><b>Linux: <code>apt install ./file.deb</code> says it cannot find the file</b></summary>

You are in the wrong folder. Run `cd ~/Downloads` (or wherever you saved it) and keep the `./` before the file name.
</details>

<details>
<summary><b>Windows: "Failed to load Python DLL" / python3xx.dll missing</b></summary>

- You are running the exe from the wrong place (`build`, or a copy moved out of `dist\ExifToolForensicStudio`). Launch it from
  `dist\ExifToolForensicStudio\` and keep `_internal` beside it.
- Antivirus quarantined a file in `_internal`. Restore it or add an exclusion, then rebuild.
- Mixed 32/64-bit Python. Use 64-bit Python and rebuild.
</details>

<details>
<summary><b>Windows: VCRUNTIME140.dll / MSVCP140.dll missing</b></summary>

Install the *Microsoft Visual C++ Redistributable 2015-2022 (x64)*: <https://aka.ms/vs/17/release/vc_redist.x64.exe>, then restart the app.
</details>

<details>
<summary><b>Windows: "Could not load the Qt platform plugin 'windows'"</b></summary>

Rebuild cleanly with `build_windows.bat` and run from `dist`. Do not copy the exe on its own.
</details>

<details>
<summary><b>Windows: ExifTool not found / not ready</b></summary>

Open **Settings** and point to `exiftool.exe`, and keep the `exiftool_files` folder next to it. If the build script cannot find it,
pass the folder explicitly: `build_windows.bat "C:\path\to\exiftool-13.65_64"`.
</details>

<details>
<summary><b>Windows: SmartScreen warning</b></summary>

The executable is unsigned. If you built it yourself, choose *More info → Run anyway*.
</details>

Anything else: **Settings → Error log** (Windows) or `~/.local/share/exiftool-forensic-studio/logs/app.log` (Linux).

## Development

```bash
# Linux edition
python3 -m unittest discover -s tests -v                  # unit + integration tests (needs exiftool and Pillow)
QT_QPA_PLATFORM=offscreen python3 tools/gui_smoke.py      # headless GUI smoke test with screenshots
./build_linux.sh deb                                      # build a .deb   (also: pyinstaller | appimage | all)
```

```bat
:: Windows edition
python -m unittest discover -s tests -v
python tools/check_names.py .
python tools/smoke_ui_stub.py
```

**Linux project layout**

```
exiftool-forensic-studio/
├── main.py · app_info.py · requirements.txt
├── install.sh · uninstall.sh · build_linux.sh
├── core/       exiftool_engine · metadata_parser · hash_engine · gps_engine · timestamp_engine · report_engine · file_handler · analysis · settings
├── ui/         main_window · dashboard · metadata_explorer · image_forensics · media_pages · gps_analysis · timestamp_analysis
│               hash_integrity · batch_processing · report_generator · history · settings · about · theme · widgets
├── database/   history_db
├── assets/     icons, styles          desktop/   exiftool-forensic-studio.desktop
└── tests/ · tools/
```

The unit tests use real ExifTool output on generated sample files. They do not replace testing on your own system with your own files.

## Limitations and forensic disclaimer

- Metadata can be edited, stripped, copied or fabricated; it does not prove that a file is authentic.
- Embedded timestamps, device and software names and GPS coordinates are claims made by the file, not verified facts.
  Embedded GPS is not a verified physical location.
- File-system timestamps change when files are copied, extracted, downloaded or moved. `FileCreateDate` is usually unavailable on Linux.
- A matching hash proves byte-identical content only.
- HEIC and RAW support depends on your installed ExifTool; where the file cannot be rendered, the embedded preview is used if present.
- The app never edits metadata, on purpose, to preserve evidence.
- Work from verified copies and follow your organisation's evidence-handling procedures.

## Credits

- **Author:** Rajatava Ghosh aka Raxed Ontto · [GitHub @RaxingR](https://github.com/RaxingR) · [LinkedIn](https://www.linkedin.com/in/rajatava-ghosh-265aa6316/)
- **ExifTool** by Phil Harvey, <https://exiftool.org>. A separate program under its own licence; this project runs it as an
  external process and does not modify it.
- Built with [PySide6 (Qt for Python)](https://doc.qt.io/qtforpython-6/) (LGPLv3) and [PyInstaller](https://pyinstaller.org).

## Special thanks

- **Mainak** and **my Malkin**
- **wake me up 4 nights**

Thank you for the support, the late nights and the push to finish it.

## Licence

No licence has been chosen yet. Add a `LICENSE` file before sharing the repository publicly; until then, all rights are reserved by the author.
