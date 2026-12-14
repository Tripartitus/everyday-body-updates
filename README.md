# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.5.5** — [download the APK](apk/everyday-body-1.5.5.apk)

SHA-256: `2d842441efcddb22e5a71d927381393b0e9a2ab77ee588f290f13b9668ebd737` · 3,772,581 bytes

1.5.5 adds Kodexen, a searchable knowledge library with 13 chapters from *Den eviga
akashiska kodexen*, food tags for nine nutrients, daily habits with reminders, weekly
counters and a safety page.

All builds from 1.5.4 on use the same signing key, so 1.5.5 installs over 1.5.4 and keeps
your saved data.

## Install 1.5.5 over 1.5.4

1. Download the APK on the phone: [everyday-body-1.5.5.apk](apk/everyday-body-1.5.5.apk).
2. Open the downloaded APK. Allow install from your browser or files app if asked.
3. Confirm the update. Saved progress stays.
4. Open nutrisum.

Coming from 1.5.3 or older? That build used an older key. Uninstall the old app first;
saved progress then resets.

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
