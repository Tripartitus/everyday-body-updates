# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.5.8** — [download the APK](apk/everyday-body-1.5.8.apk)

SHA-256: `dfc0486203022a124aa241b9e6b1809379e30878c8785f2afd5a87b53d9424cc` · 4,702,653 bytes

1.5.8 adds a pulse scan: put your fingertip over the rear camera and flash, hold still for
30 seconds and read your pulse as beats per minute with a quality label. Good and fair
readings can be saved and appear in a short history marked "Puls". The scan measures heart
rate only. Oxygen and blood pressure need other sensors.

1.5.7 gave the app a new icon: a red heart with a soft shadow and a warm glow on a deep,
fluid background.

1.5.6 fixed the in-app update download and added the red heart icon. In 1.5.5 the download
stopped at once, because the update plugin was not registered with the app shell.

**Coming from 1.5.5 or older?** Install the new APK by hand one time. The in-app download in
1.5.5 does not work. From 1.5.6 on, Settings → App updates downloads and installs normally.

All builds from 1.5.4 on use the same signing key, so 1.5.8 installs over older versions and
keeps your saved data.

## Install 1.5.8 by hand

1. Download the APK on the phone: [everyday-body-1.5.8.apk](apk/everyday-body-1.5.8.apk).
2. Open the downloaded APK. Allow install from your browser or files app if asked.
3. Confirm the update. Saved progress stays.
4. Open nutrisum. Tap the pulse card on Today to try the scan.

Coming from 1.5.3 or older? That build used an older key. Uninstall the old app first;
saved progress then resets.

## Update from the app (1.5.6 and later)

1. Open **Settings → App updates**.
2. Tap **Check for updates**.
3. When a new version is shown, tap **Download and install**.
4. Android asks once to allow installs from nutrisum. Allow it, then confirm the install.

The app reads [`latest.json`](latest.json), compares the version with the installed app,
downloads the APK, checks the file size and SHA-256 and opens the Android installer. If the
download fails, the app shows a short reason: no network, server error, not enough space,
damaged file or a blocked installer. No store is involved.

## Files

- `latest.json` — current version, APK link, size, checksum and short notes in English and Swedish.
- `apk/` — signed release APKs. Each new version gets a new file name.

Every APK from 1.5.4 on is signed with the same key, so a new version installs over the old one
and keeps the saved data. Android rejects any build that is not signed with that key. The app
package stays `com.everydaybody.app`.

Made by Cabelotus.
