# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.5.3** — [download the APK](apk/everyday-body-1.5.3.apk)

SHA-256: `be4842dc0ef6d1125b3f1160b3ff8225064cc7e04045525e3fb9772143fde586` · 3,739,813 bytes

This is the same file as `everyday-body-1.5.3.apk` in the
[nutrisum release v1.5.3](https://github.com/Tripartitus/nutrisum/releases/tag/v1.5.3).
The app reads this repository, so the newest APK is always copied here too.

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

Made by Cabelotus.
