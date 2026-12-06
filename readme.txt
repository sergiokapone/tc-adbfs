AdbFS 1.1 - an Android phone in Total Commander (file system plugin, 32 and 64 bit)
====================================================================================

Shows an Android phone as a folder in Network Neighborhood ("Android (ADB)") over ADB:
USB cable or wireless debugging. Freeware.

INSTALLATION
  1. Get adb.exe (Google SDK Platform-Tools, portable zip) and unpack it anywhere.
  2. Open AdbFS-1.1.zip in Total Commander and confirm.
  3. Network Neighborhood (Ctrl+\) > Android (ADB) > Settings > "Path to adb.exe".
     (Not needed when adb.exe is in PATH or next to the plugin.)

CONNECTING
  Cable: Developer options > USB debugging, plug in, allow this PC.
  Wi-Fi (Android 11+): Developer options > Wireless debugging. Once: "Pair..." (IP:port and
  code of the pairing window). Then "Connect..." (IP:port of the main screen; the port changes
  each time). Command line: quote connect 192.168.1.5:37000 | quote pair | quote settings

INSIDE A PHONE
  Files            browse, copy both ways (F5/F6), create folders, rename, delete; times are kept.
  Android root     browse / (most of it is hidden without root).
  Apps             <package>.apk. F5 = copy the APK out (split apps become .apks).
                   Copy an .apk / .apks IN (into Apps or the phone folder) = install (adb install -r);
                   into Files it asks "install or copy?". Delete = uninstall (asks first).
                   F3 = version, dates, paths. Columns: Source, Version code.
  System apps      the same; uninstall = pm uninstall --user 0 (undo: cmd package install-existing <package>).
  Screenshots      "Screen now.png" is a live screenshot (F3 shows, F5 saves) + the phone's own screenshots.
                   "Screen recording.mp4": F5 records the phone screen (up to 180 s); the Cancel button of the progress
                   window stops the recording and keeps the video.
  Logcat           Log (all / errors / crashes / events).txt, taken when opened or copied.
  Device info.txt  model, Android, battery, storage, memory, screen, Wi-Fi address.
  Terminal         opens Windows Terminal with the adb shell of this phone.
  Disconnect       (Wi-Fi phones) adb disconnect.

SETTINGS  the "Settings" row, or AdbFS.ini next to the plugin (see AdbFS.ini.example).

LIMITS  adb runs as the normal shell user (no root); apps are shown by package name; no .xapk yet.

Bugs and questions: https://github.com/sergiokapone/tc-adbfs
