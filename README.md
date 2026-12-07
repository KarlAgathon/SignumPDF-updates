# SIGNUM PDF – updates

This repository only distributes **approved Stable builds** of SIGNUM PDF for the app's built-in Smart Update.
It contains no source code.

- `stable.json` – the update manifest the app reads (version, download address, SHA-256, size, signing certificate, release notes)
- Releases – the signed APK files

The app installs an update only after checking the package name, the SHA-256 checksum, the size, the SIGNUM
signing certificate and that the version is newer than the installed one; Android then asks the user to confirm.
Test builds are never published here.
