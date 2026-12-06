# AdbFS — an Android phone in Total Commander

**AdbFS** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows an Android phone as a folder in Network Neighborhood, over **ADB** (USB cable or wireless debugging). Old ADB plugins are abandoned and MTP is glitchy: this one talks to the phone through `adb`, so it is fast and predictable.

- **Files** – browse the phone's storage, copy both ways (F5 / F6), create folders, rename, delete. Modification times are kept.
- **Apps** – every user app as `<package>.apk`. **F5 copies the APK out** (an app made of several parts becomes an `.apks` archive). **Copy an `.apk` / `.apks` in = install** (`adb install -r`). **Delete = uninstall** (asks first). F3 shows the version, install time and paths. Extra columns: *Source* (Google Play, Xiaomi GetApps, APK file, system) and *Version code*.
- **System apps** – the same, uninstall is `pm uninstall --user 0` and can be undone (`cmd package install-existing <package>`).
- **Screenshots** – `Screen now.png` is a **live screenshot** (F3 shows it, F5 saves it), next to the screenshots the phone has already saved.
- **Screen recording** – `Screen recording.mp4`: **F5 records the phone screen** (`screenrecord`, up to 180 s, H.264). A progress window runs; its **Cancel button stops the recording and keeps the video**. F3 / Enter only describe the row. Options: `RecordSeconds`, `RecordOptions` (for example `--size 720x1600`).
- **Logcat** – log files (all, errors, crashes, events), taken when you open or copy them.
- **Device info** – model, Android version, battery, storage, memory, screen, Wi-Fi address.
- **Terminal** – opens Windows Terminal with the `adb shell` of this phone.
- **Android root** – browse `/` (Android hides most of it without root).
- **Connect… / Pair…** – connect a phone over Wi-Fi from inside Total Commander.
- **Settings window** (light and dark), own icons, 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs.

Freeware. Version **1.1**. [Download](https://github.com/sergiokapone/tc-adbfs/releases/latest)

## Installation

1. Get **adb.exe**: the portable [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) zip from Google. Unpack it anywhere.
2. Open `AdbFS-1.1.zip` in Total Commander and confirm (or: Configuration › Options › Plugins › File system plugins › Add › `AdbFS.wfx64`).
3. Tell the plugin where `adb.exe` is: Network Neighborhood (`Ctrl+\`) › *Android (ADB)* › **Settings** › *Path to adb.exe*. (Not needed when `adb.exe` is in `PATH` or next to the plugin.)

## Connecting the phone

- **Cable:** on the phone enable *Developer options › USB debugging*, plug it in and allow this PC. The phone appears in the plugin root.
- **Wi-Fi (Android 11+):** *Developer options › Wireless debugging*. First time only: **Pair…** (IP:port and the 6-digit code of the *Pair device with pairing code* window). Then **Connect…** (IP:port of the main *Wireless debugging* screen; the port changes every time the option is switched on). A paired phone is remembered by adb.
- Command line of Total Commander: `quote connect 192.168.1.5:37000`, `quote pair`, `quote settings`.

## What the rows do

| Row | Enter / F5 | F3 |
|---|---|---|
| Connect… / Pair… | asks for the address (and code), runs `adb connect` / `adb pair` | explains it |
| Terminal | opens a terminal with `adb -s <phone> shell` (key `Terminal` in the ini changes the program) | explains it |
| Disconnect (Wi-Fi phones) | `adb disconnect` | explains it |
| `Screen now.png` | F5 saves a fresh screenshot | shows it |
| `Device info.txt`, `Log (…).txt` | open / copy a fresh text | shows it |
| `<package>.apk` | F5 copies the APK (`.apks` for split apps) | version, dates, paths |

Nothing is changed on the phone unless you copy, rename, delete or install something yourself. Uninstalling asks first (`ConfirmUninstall=1`).

## Settings (`AdbFS.ini` next to the plugin, or the *Settings* row)

`Adb`, `ConnectDefault`, `Timeout`, `LogLines`, `ScreenshotDirs`, `ApkAsk` (an APK copied into *Files*: ask "install or copy?"), `ConfirmUninstall`, `SystemApps`, `AndroidRoot`, `RecordSeconds`, `RecordOptions`, `Terminal`, `DefaultColumns`, `SettingsEntry`, `Theme` (auto / light / dark), `Language`, `Debug` (writes `AdbFS.log`). See `AdbFS.ini.example`.

## Limits

- ADB runs as the normal `shell` user, not root: private data of other apps and most system folders cannot be read.
- Apps are shown by package name (Android does not give names and icons over ADB).
- `.xapk` is not installed yet; `.apk` and `.apks` are.
- The Ghisler panel has no tooltips for plugin rows.

## License

Freeware, see `LICENSE.txt`: free for private and commercial use, redistribute the unmodified archive, source code is not published.

## Changelog

### 1.1 (2026-12-06)
- Screen recording (`Screen recording.mp4` in Screenshots).
- F3 on any row of a phone that went offline now explains what to do instead of an error; an offline phone is found again after a restart of Total Commander.
- APK copied into the phone folder or into *Apps* installs it; into *Files* it asks first.

### 1.0 (2026-12-06)
First release.
