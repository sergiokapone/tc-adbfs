# AdbFS — an Android phone in Total Commander

**AdbFS** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows an Android phone as a folder in Network Neighborhood, over **ADB** (USB cable or wireless debugging). Old ADB plugins are abandoned and MTP is glitchy: this one talks to the phone through `adb`, so it is fast and predictable.

- **Internal storage** and **SD card** – browse the phone's storage, copy both ways (F5 / F6), create folders, rename, delete. Modification times are kept.
- **Apps** – every user app as `<package>.apk`. **F5 copies the APK out** (an app made of several parts becomes an `.apks` archive). **Copy an `.apk` / `.apks` in = install** (`adb install -r`). **Delete = uninstall** (asks first). F3 shows the version, install time and paths. Extra columns: *Source* (Google Play, Xiaomi GetApps, APK file, system) and *Version code*.
- **System apps** – the same, uninstall is `pm uninstall --user 0` and can be undone (`cmd package install-existing <package>`).
- **Your own folders next to *Camera photos*:** open a folder, go back to the phone folder and press *Add a folder here...* (or Alt+Enter on any file in it). The shortcuts belong to that phone only; F8 removes only the shortcut.
- **Camera photos** and **Downloads** – one-step folders (`DCIM/Camera`, `Download`) with all file operations.
- **Screenshots** – `Screen now.png` is a **live screenshot** (F3 shows it, F5 saves it), next to the screenshots the phone has already saved.
- **Screen recording** – `Screen recording.mp4`: **F5 records the phone screen** (`screenrecord`, up to 180 s, H.264). A progress window runs; its **Cancel button stops the recording and keeps the video**. F3 / Enter only describe the row. Options: `RecordSeconds`, `RecordOptions` (for example `--size 720x1600`).
- **Logcat** – log files (all, errors, crashes, events), taken when you open or copy them.
- **Device info** – model, Android version, battery, storage, memory, screen, Wi-Fi address.
- **Terminal** – opens Windows Terminal with the `adb shell` of this phone.
- **Android root** – browse `/` (Android hides most of it without root).
- **Connect…** – finds phones with Wireless debugging in the network by itself (mDNS) and connects them, no IP or port to type; a phone that dropped (sleep, new IP or port) is found and reconnected again when you open the plugin. **Pair…** shows a **QR code**: scan it on the phone (Pair device with QR code) and the pairing and connection are done by the plugin; a button leads to the 6-digit code dialog.
- **Phone screen on PC** – opens the phone screen in a window with mouse and keyboard control (the free program [scrcpy](https://github.com/Genymobile/scrcpy), unpack it next to the plugin or set `Scrcpy=`). The switch row **Phone screen [off/ON]** wakes or locks the phone.
- **PC on the phone [off/ON]** – shows the PC screen on the phone (portable RustDesk, direct IP, no cloud).
- **Settings window** (light and dark), own icons, 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs.

Freeware. Version **1.5.4**. [Download](https://github.com/sergiokapone/tc-adbfs/releases/latest)

## Installation

1. Get **adb.exe**: the portable [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) zip from Google. Unpack it anywhere.
2. Open `AdbFS-1.5.4.zip` in Total Commander and confirm (or: Configuration › Options › Plugins › File system plugins › Add › `AdbFS.wfx64`).
3. Tell the plugin where `adb.exe` is: Network Neighborhood (`Ctrl+\`) › *Android (ADB)* › **Settings** › *Path to adb.exe*. (Not needed when `adb.exe` is in `PATH` or next to the plugin.)

## Connecting the phone

You need `adb.exe` once: download *SDK Platform-Tools* from Google (portable zip), unpack it anywhere and set its path in the plugin's **Settings** row (key `Adb`).

### Over Wi-Fi (Android 11+), step by step

Phone and PC must be in the same Wi-Fi network.

1. **Phone, once:** *Settings › About phone* – tap *Build number* 7 times (developer mode). Then *Settings › System › Developer options* – switch on **Wireless debugging** and allow it for this network.
2. **Total Commander:** open the plugin (*Network › File system plugins › AdbFS*) and press Enter on **Pair…**. A window with a **QR code** appears.
3. **Phone:** *Developer options › Wireless debugging › Pair device with QR code* – point the camera at the code. The plugin pairs and connects by itself; the phone appears in the plugin root as a folder. (No QR? The window has a button for the old way: *Pair device with pairing code* and the 6-digit code.)
4. **Next times:** just press Enter on **Connect…** – the plugin looks for phones with Wireless debugging in the network (mDNS) and connects them, no IP or port to type. A phone that dropped (sleep, new IP or port) is found again when you open the plugin. If nothing is found, *Connect…* asks for the `IP:port` from the *Wireless debugging* screen.

Pairing is remembered by the phone and by adb, so step 2-3 are needed only once per PC. When you are done, switch *Wireless debugging* off.

### By cable

*Developer options › USB debugging* on, plug the phone in and allow this PC on the phone screen. The phone appears in the plugin root.

Command line of Total Commander: `quote connect 192.168.1.5:37000`, `quote pair`, `quote settings`.

## Screens: phone on PC and PC on phone

- **Phone screen on PC** (row inside a phone): opens the phone screen in a window with mouse and keyboard control. Needs the free [scrcpy](https://github.com/Genymobile/scrcpy): unpack its portable zip into a `scrcpy` folder next to the plugin, or set `Scrcpy=` to its `scrcpy.exe`. `ScrcpyArgs=--turn-screen-off` darkens the phone while mirroring. The switch row **Phone screen [off/ON]** wakes or locks the phone.
- **PC on the phone [off/ON]** – shows the PC screen on the phone (portable RustDesk, direct IP, no cloud).
- **PC on the phone [off/ON]** (one switch row in the plugin root: the name shows the state, Enter toggles): shows the PC screen on the phone through the free [RustDesk](https://github.com/rustdesk/rustdesk) in *direct IP* mode, no account and no cloud.
  1. Download the portable `rustdesk-x.x.x-x86_64.exe` (do **not** install it), run it once, close the *Install* hint with the cross. In its window open *Security*: set a **permanent password** and switch on **Direct IP access**. Close RustDesk.
  2. Unpack/copy RustDesk to a `rustdesk` folder next to the plugin (or set `RustDesk=` to `rustdesk.exe`). A portable copy (`rustdesk.exe` and its `data` folder) is enough.
  3. With the phone connected over adb, press Enter on **PC on the phone [off]**. The plugin starts RustDesk on the PC, checks that the RustDesk app is on the phone (if not, it offers to install it over adb from the official APK on GitHub, downloaded for you; the phone may ask to confirm) and **opens RustDesk on the phone already connected, nothing to type**. Without a phone connected over adb it shows `PC-address:21118` and the password to type into the phone app.
  4. Enter on the row again switches it off. Use it only in a trusted home network.

- **PC remote on the phone [off/ON]** (one switch row in the plugin root: the name shows the state, Enter toggles): a small page with big buttons **Shut down, Restart, Sleep, Lock, Cancel shutdown** for the phone browser (port 21119, home network only, every action needs a password, created on first start and kept in `AdbFS.ini` as `RemotePassword`). With the phone connected over adb the plugin opens the page on the phone by itself; "Add to home screen" in the browser menu gives a button on the phone screen. It works while Total Commander is open. It cannot switch a PC on: a switched-off PC listens to nothing (Wake-on-LAN works rarely, almost never over Wi-Fi).

## What else you need (and where to get it)

The plugin itself is one small file; it drives other free programs. Nothing is bundled. If a program is missing, the plugin says so, explains what to do and offers to open the download page.

| Program | Needed for | Required | Where to get it | Where to put it |
|---|---|---|---|---|
| **adb** (SDK Platform-Tools) | everything | yes | [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools) – *Platform-Tools for Windows* zip | anywhere; set `Adb=` (Settings row), or a `platform-tools` folder next to the plugin |
| **scrcpy** | *Phone screen on PC* | no | [github.com/Genymobile/scrcpy/releases](https://github.com/Genymobile/scrcpy/releases/latest) – `scrcpy-win64-….zip` | `scrcpy` folder next to the plugin, or `Scrcpy=` |
| **RustDesk** | *PC on the phone: start / stop* | no | [github.com/rustdesk/rustdesk/releases](https://github.com/rustdesk/rustdesk/releases/latest) – the portable `rustdesk-….-x86_64.exe` (do not install); plus the *RustDesk* app on the phone | `rustdesk` folder next to the plugin, or `RustDesk=` |

On the phone: nothing to install for adb and scrcpy; RustDesk needs its Android app.

## What the rows do

| Row | Enter / F5 | F3 |
|---|---|---|
| Connect… / Pair… | asks for the address (and code), runs `adb connect` / `adb pair` | explains it |
| Terminal | opens a terminal with `adb -s <phone> shell` (key `Terminal` in the ini changes the program) | explains it |
| Disconnect (Wi-Fi phones) | `adb disconnect` | explains it |
| `Screen now.png` | F5 saves a fresh screenshot | shows it |
| `Device info.txt`, `Log (…).txt` | open / copy a fresh text | shows it |
| `<package>.apk` | F5 copies the APK (`.apks` for split apps) | version, dates, paths |

Nothing is changed on the phone unless you copy, rename, delete or install something yourself. Uninstalling asks first (`ConfirmUninstall=1`), and so does deleting files from the phone (`ConfirmDelete=1`).

## Settings (`AdbFS.ini` next to the plugin, or the *Settings* row)

`Adb`, `ConnectDefault`, `Timeout`, `LogLines`, `ScreenshotDirs`, `ApkAsk` (an APK copied into *Files*: ask "install or copy?"), `ConfirmUninstall`, `ConfirmDelete`, `SystemApps`, `AndroidRoot`, `RecordSeconds`, `RecordOptions`, `AutoConnect`, `Scrcpy`, `ScrcpyArgs`, `Terminal`, `DefaultColumns`, `SettingsEntry`, `Theme` (auto / light / dark), `Language`, `Debug` (writes `AdbFS.log`). See `AdbFS.ini.example`.

## Limits

- ADB runs as the normal `shell` user, not root: private data of other apps and most system folders cannot be read.
- Apps are shown by package name (Android does not give names and icons over ADB).
- `.xapk` is not installed yet; `.apk` and `.apks` are.
- The Ghisler panel has no tooltips for plugin rows.

## License

Freeware, see `LICENSE.txt`: free for private and commercial use, redistribute the unmodified archive, source code is not published.

## Changelog

### 1.5.4 (2026-12-14)
- **Clear messages instead of "failed" / "no answer":** if `adb.exe` is missing or does not start (for example `AdbWinApi.dll` is not next to it) the plugin says so and tells what to do; a failed *Connect...* or *Pair...* lists the usual causes (Wireless debugging off, other network, phone not paired yet).
- **`Adb=` may be a folder:** pointing the setting to the `platform-tools` folder now works (the plugin takes `adb.exe` inside it); before, it silently failed.
- **The QR pairing window tells when a phone is already connected** (pairing is only needed for a new phone).

### 1.5.3 (2026-12-14)
- **Faster phone folder:** opening a phone takes 0.15-0.25 s instead of 0.5-1.8 s (the SD card is read from the phone's mount list, and the screen state comes in the same call).
- **The list of phones is read without blocking other work**, and the plugin root reuses a list younger than 1 s.
- **Safer with very long names and paths:** all texts are always terminated, nothing is written outside its buffer. The log is limited to 4 MB (`AdbFS.log.old` keeps the older part).
- **`Debug=1` now logs how long each action took:** opening a folder, copying a file, running an item.

### 1.5.2 (2026-12-13)
- **Several phones:** *PC on the phone* and *PC remote on the phone* ask which phone to use ("Yes = this phone, No = the next one"); with one phone nothing is asked.
- **F8 / Delete says what it is going to do.** On the files of the phone: "Delete from the PHONE for good? There is no recycle bin" (one question per operation; `ConfirmDelete=0` or the settings window turns it off). On a phone folder: "Disconnect the phone? Nothing on it is deleted". On a shortcut: "Remove the shortcut? The folder stays". On a built-in folder: it cannot be deleted.
- **A disconnected phone stays disconnected.** It disappears from the list and is not reconnected by itself (adb used to bring it straight back) until you press *Connect...* or *Pair...*.
- **Fixed a phantom second row** of the same phone: an adb name with a space in it (`...(2)._adb-tls-connect._tcp`) was read wrongly.
- The phone name is remembered (`[Names]` in `AdbFS.ini`), so it is never shown as a model code. *Connect...* also asks adb for phones when its own search finds none.

### 1.5.1 (2026-12-13)
- **F8 / Delete on a phone folder only disconnects the phone.** Before, Total Commander treated it as "delete everything inside". F8 on the built-in folders (Internal storage, Downloads, Camera photos, Apps...) now does nothing.
- **One row per phone.** adb often lists the same phone twice (two connect services); the plugin shows it once, named `Phone name [hardware serial]`, and *Disconnect* / F8 drops all its entries.

### 1.5 (2026-12-06)
- *Device info* is written in plain words (charging, temperature, battery health, free space) instead of raw Android numbers.
- Opening the plugin is instant when the phone is off or asleep: the search for it now runs in the background and the panel is re-read when it shows up.
- Your own folder shortcuts inside each phone folder.

### 1.4 (2026-12-06)
- *Camera photos* and *Downloads* folders next to *Screenshots*.

### 1.3 (2026-12-06)
- One switch row per function (PC on the phone, PC remote, phone screen); the name and icon show the state.
- `.xapk` install (split APKs and OBB data): drop it into *Apps* like an APK.

### 1.2 (2026-12-06)
- *Pair...* shows a QR code; the pairing and the connection are automatic.
- *Connect...* finds phones by itself (own mDNS search) and reconnects a dropped phone when the plugin is opened.
- microSD card as its own folder next to *Internal storage* (the old *Files* name still works in saved paths).
- *Phone screen on PC* (scrcpy) and *Screen on* / *Screen off* rows.
- *PC on the phone: start / stop* (portable RustDesk, direct IP): the plugin offers to install the app on the phone and opens it with the address and password filled in.
- *PC remote on the phone: start / stop*: a page with Shut down, Restart, Sleep, Lock and Cancel buttons, opened on the phone with the password filled in.
- A missing adb / scrcpy / RustDesk is explained and the download page offered.
- Fixed: copying a file from the phone into a drive root (for example `C:\`) failed.

### 1.1 (2026-12-06)
- Screen recording (`Screen recording.mp4` in Screenshots).
- F3 on any row of a phone that went offline now explains what to do instead of an error; an offline phone is found again after a restart of Total Commander.
- APK copied into the phone folder or into *Apps* installs it; into *Files* it asks first.

### 1.0 (2026-12-06)
First release.
