AdbFS 1.5.4 - an Android phone in Total Commander (file system plugin, 32 and 64 bit)
====================================================================================

Shows an Android phone as a folder in Network Neighborhood ("Android (ADB)") over ADB:
USB cable or wireless debugging. Freeware.

INSTALLATION
  1. Get adb.exe (Google SDK Platform-Tools, portable zip) and unpack it anywhere.
  2. Open AdbFS-1.5.4.zip in Total Commander and confirm.
  3. Network Neighborhood (Ctrl+\) > Android (ADB) > Settings > "Path to adb.exe".
     (Not needed when adb.exe is in PATH or next to the plugin.)

CONNECTING
  Needs adb.exe once: Google "SDK Platform-Tools" (portable zip); set its path in the plugin's
  Settings row (key Adb).
  Wi-Fi (Android 11+), phone and PC in the same network:
   1. Phone, once: Settings > About phone > tap Build number 7 times; then Developer options >
      switch on "Wireless debugging".
   2. In TC open the plugin, Enter on "Pair..." - a QR code appears.
   3. Phone: Developer options > Wireless debugging > "Pair device with QR code", point the
      camera at it. Pairing and connection are automatic; the phone appears as a folder.
      (Button in the window: the old way with the 6-digit code.)
   4. Next times: Enter on "Connect..." finds the phone by itself (no IP/port); a dropped
      phone is reconnected when you open the plugin.
  Cable: Developer options > USB debugging, plug in, allow this PC.
  Command line: quote connect 192.168.1.5:37000 | quote pair | quote settings
  When done, switch "Wireless debugging" off.

PC REMOTE ON THE PHONE
  Switch row "PC remote on the phone [off/ON]": a page with buttons Shut down, Restart, Sleep, Lock, Cancel
  for the phone browser (port 21119, home network, password in AdbFS.ini RemotePassword, created on the
  first start). With the phone over adb it opens by itself. Works while Total Commander is open; cannot
  switch a PC on.

WHAT ELSE YOU NEED (nothing is bundled; a missing program is explained and the plugin offers to open its download page)
  adb (required)     developer.android.com/tools/releases/platform-tools  -> Adb= or folder platform-tools next to the plugin
  scrcpy (optional)  github.com/Genymobile/scrcpy/releases/latest         -> folder scrcpy next to the plugin or Scrcpy=
  RustDesk (optional) github.com/rustdesk/rustdesk/releases/latest (portable exe + the phone app) -> folder rustdesk or RustDesk=

SCREENS
  Phone screen on PC: row inside a phone; needs scrcpy (portable zip, folder "scrcpy" next to
  the plugin or Scrcpy= in the ini).
  PC on the phone: switch row "PC on the phone [off/ON]" in the plugin root; uses the free
  portable RustDesk in direct IP mode: run it once, Security: set a permanent password and
  switch on Direct IP access; put it in a folder "rustdesk" next to the plugin (or RustDesk=).
  With the phone connected over adb press Enter on it: the plugin checks the RustDesk app on the phone (offers to install the APK from GitHub if missing) and opens it already connected, nothing to type.
  Enter again switches it off. Home network only.

XAPK
  .xapk files install like .apk (drop into Apps).

YOUR OWN FOLDERS
  Open a folder, go back to the phone folder, Enter on "Add a folder here..." (or Alt+Enter on a file in it).
  The shortcut is a folder next to "Camera photos", kept per phone. F8 removes only the shortcut.

INSIDE A PHONE
  Internal storage browse, copy both ways (F5/F6), create folders, rename, delete; times are kept.
  SD card          the microSD card as its own folder (same operations).
  Android root     browse / (most of it is hidden without root).
  Apps             <package>.apk. F5 = copy the APK out (split apps become .apks).
                   Copy an .apk / .apks IN (into Apps or the phone folder) = install (adb install -r);
                   into Files it asks "install or copy?". Delete = uninstall (asks first).
                   F3 = version, dates, paths. Columns: Source, Version code.
  System apps      the same; uninstall = pm uninstall --user 0 (undo: cmd package install-existing <package>).
  Camera photos, Downloads   one-step folders (DCIM/Camera, Download).
  Screenshots      "Screen now.png" is a live screenshot (F3 shows, F5 saves) + the phone's own screenshots.
                   "Screen recording.mp4": F5 records the phone screen (up to 180 s); the Cancel button of the progress
                   window stops the recording and keeps the video.
  Logcat           Log (all / errors / crashes / events).txt, taken when opened or copied.
  Device info.txt  model, Android, battery, storage, memory, screen, Wi-Fi address.
  Phone screen on PC  opens the phone screen in a window (scrcpy, unpacked next to the plugin or Scrcpy= in the ini).
  Phone screen [off/ON]  switch: wake / lock the phone.
  Terminal         opens Windows Terminal with the adb shell of this phone.
  Disconnect       (Wi-Fi phones) adb disconnect.

SETTINGS  the "Settings" row, or AdbFS.ini next to the plugin (see AdbFS.ini.example).

LIMITS  adb runs as the normal shell user (no root); apps are shown by package name; no .xapk yet.

Bugs and questions: https://github.com/sergiokapone/tc-adbfs
