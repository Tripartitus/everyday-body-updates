# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.5.4** — [download the APK](apk/everyday-body-1.5.4.apk)

SHA-256: `8e63b3773bb21bc4c66ecbe89ace78377f0c0df0d4369217bae373024fcf1e52` · 3,748,005 bytes

**1.5.4 has a new signing key.** Android cannot install it over 1.5.3. Uninstall the old app
first; saved progress resets. All later builds use the same new key.

## Install 1.5.4 over 1.5.3

1. Download the APK on the phone: [everyday-body-1.5.4.apk](apk/everyday-body-1.5.4.apk).
2. Uninstall nutrisum. Saved progress resets.
3. Open the downloaded APK. Allow install from your browser or files app if asked.
4. Open nutrisum.

## Update from the app (1.5.4 and later)

1. Open **Settings → App updates**.
2. Tap **Check for updates**.
3. When a new version is shown, tap **Download and install**.
4. Android asks once to allow installs from nutrisum. Allow it, then confirm the install.

The app reads [`latest.json`](latest.json), compares the version with the installed app,
downloads the APK, checks the SHA-256 and opens the Android installer. No store is involved.

## Files

- `latest.json` — current version, APK link, size, checksum and short notes in English and Swedish.
- `apk/` — signed release APKs. Each new version gets a new file name.

Every APK from 1.5.4 on is signed with the same key, so a new version installs over the old one
and keeps the saved data. Android rejects any build that is not signed with that key. The app
package stays `com.everydaybody.app`.

Made by Cabelotus.
