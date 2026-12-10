# Chudmich releases

Signed Android builds of Chudmich, a personal build of the [Immich](https://github.com/immich-app/immich) mobile app (package `app.alextran.immich.jinn`).

This repository holds release files only. Each release has two assets:

- `chudmich-<version>.apk`: the arm64 APK, signed with the Chudmich release key (certificate SHA-256 starts `13ee70be` and ends `af7847`).
- `chudmich-update.json`: what the app's in-app updater reads (`versionName`, `versionCode`, `apkUrl`, `sha256`, `size`, `notes`).

The app reads `releases/latest/download/chudmich-update.json`, so the newest release must be marked **Latest** (not a prerelease). It downloads the APK, checks its size and SHA-256 against the manifest, and Android installs it only when it has the same package name, a higher version code and the same signing key as the installed app.

Immich is licensed under the GNU AGPL v3.0.
