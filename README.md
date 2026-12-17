# ReLink

[Download the Windows preview](https://github.com/ProjecttLab/Wifi-Watchdog/raw/refs/heads/main/ReLink.zip)

ReLink monitors an internal PCI Wi-Fi adapter. Extract the ZIP and open ReLink.exe. Recovery starts on launch. Approve Windows elevation for hardware repairs. Pause before intentionally disconnecting. The app can restart the adapter, rescan its parent bus and start WLAN AutoConfig. It does not uninstall drivers.

Requires Windows 10 version 2004 or newer or Windows 11, with .NET Framework 4.8. The Windows executable is not Authenticode signed. The in-app updater verifies a separate RSA-signed manifest and the full package checksum. Check for updates from the main window. Confirm the restart to install a newer release. The files under updates are for the app.

Preview builds require testing on real Windows hardware. A physically faulty card may require service.
