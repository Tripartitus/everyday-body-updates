# Everyday Body updates

This is the update channel for **nutrisum** (formerly Everyday Body), a small Android
manual for everyday biological health. The repository holds signed APKs and one small JSON
file. It has no source code, build scripts or signing keys.

**Latest: 1.6.0** — [download the APK](apk/everyday-body-1.6.0.apk)

SHA-256: `7a15e2223870badfc6b171252a87aa9c1bd9dd8709729a51aeaa44c5f9f30c90` · 4,727,229 bytes

1.6.0 adds two knowledge chapters to the Manual. **Polyphenols and mushroom compounds** is a
food-based guide to proanthocyanidins, other polyphenols and anthocyanins, mushroom
beta-glucans, ergothioneine and the Reishi distinction, with the Swedish grocery mushroom
names, preparation tips, an example weekly eating pattern, an evidence summary and the
selected references. **The human fibrinolytic system** explains how the body breaks down
blood clots: the main components, how fibrinolysis stays local to a clot, factors linked to
altered balance, exercise and vessel health, nutrition and supplement facts, anticoagulants
versus antiplatelet and thrombolytic medicines, tests such as D-dimer, practical vascular
health steps, an evidence summary and a glossary. Both chapters are in English and Swedish
and show clear safety warnings where they matter. Everything from 1.5.9 works as before.

1.5.9 added a heart on the pulse scan screen that beats with the pulse the camera detects.

1.5.8 added the pulse scan: put your fingertip over the rear camera and flash, hold still for
30 seconds and read your pulse as beats per minute with a quality label. Good and fair
readings can be saved and appear in a short history marked "Puls". The scan measures heart
rate only. Oxygen and blood pressure need other sensors.

**Coming from 1.5.5 or older?** Install the new APK by hand one time. The in-app download in
1.5.5 does not work. From 1.5.6 on, Settings → App updates downloads and installs normally.

All builds from 1.5.4 on use the same signing key, so 1.6.0 installs over older versions and
keeps your saved data.

## Install 1.6.0 by hand

1. Download the APK on the phone: [everyday-body-1.6.0.apk](apk/everyday-body-1.6.0.apk).
2. Open the downloaded APK. Allow install from your browser or files app if asked.
3. Confirm the update. Saved progress stays.
4. Open nutrisum. Open the Manual tab and find chapters 23 and 24.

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
