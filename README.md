# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.5.2** — [download the APK](apk/everyday-body-1.5.2.apk)

SHA-256: `8f67a8db3de4e3ca4331b92708575cda1d53307cb18c22b8eb6262a8dd712865` · 3,739,813 bytes

## Update from the app

1. Open **Settings → App updates**.
2. Tap **Check for updates**.
3. When a new version is shown, tap **Download and install**.
4. Android asks once to allow installs from nutrisum. Allow it, then confirm the install.

The app reads [`latest.json`](latest.json), compares the version with the installed app,
downloads the APK, checks the SHA-256 and opens the Android installer. No store is involved.

## Files

- `latest.json` — current version, APK link, size, checksum and short notes in English and Swedish.
- `apk/` — signed release APKs. Each new version gets a new file name.

Every APK is signed with the same key as the earlier builds, so a new version installs
over the old one and keeps the saved data. Android rejects any build that is not signed
with that key. The app package stays `com.everydaybody.app`.
