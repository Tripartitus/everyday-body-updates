# Everyday Body updates

This is the update channel for **Everyday Body**, a small Android manual for everyday
biological health. The repository holds signed APKs and one small JSON file. It has no source
code, build scripts or signing keys.

**Latest: 1.4.0** — [download the APK](apk/everyday-body-1.4.0.apk)

SHA-256: `dc8db8877a0edb110dfc529da864324751da516a00b2d761965a5646d8c19175`

## Update from the app

1. Open **Settings → App updates**.
2. Tap **Check for updates**.
3. When a new version is shown, tap **Download and install**.
4. Android asks once to allow installs from Everyday Body. Allow it, then confirm the install.

The app reads [`latest.json`](latest.json), compares the version with the installed app,
downloads the APK, checks the SHA-256 and opens the Android installer. No store is involved.

## Files

- `latest.json` — current version, APK link, size, checksum and short notes in English and Swedish.
- `apk/` — signed release APKs. Each new version gets a new file name.

Every APK is signed with the same key as the earlier Everyday Body builds, so a new version
installs over the old one and keeps the saved data. Android rejects any build that is not
signed with that key.
