# Archive — the original Exway app

Exway pulled the original Android app from the Play Store. Their own support page still
tells R1/R2 remote owners to "download the Exway app instead" of ExSkate — but the listing
it points at is gone, so following that instruction leads nowhere. This directory is a
local copy of that app so the Wave stays usable regardless of what any store does next.

Archived on 2026-08-29.

## Also here: firmware

[`firmware/`](firmware/README.md) holds 17 Wave firmware images extracted from these APKs,
2020–2022, including SE-02.01.12 — the last one Exway shipped. Exway's update server is
gone, but the firmware was never only on the server.

## Which app do I actually need?

| Remote generation | App | Status |
| --- | --- | --- |
| R1 / R2 (incl. this Wave V1) | **Exway** — `com.exway.app` | Delisted from Play Store. Archived here. |
| R3 and newer (3rd gen hardware+) | **ExSkate** — `com.exwaydd.android` | Still on the Play Store. Does **not** support this board. |

### The naming is a mess — all four of these are the same app

- **"Exway"** — the launcher label on your phone once installed
- **"Exwayboard"** — the store listing title, and what APK mirrors call it
- **"Exway Skateboard"** — how it's often described in forum posts and guides
- **`com.exway.app`** — the package name, and the only unambiguous identifier

If you're searching a mirror, search the package name.

## Provenance

Every file here was pulled from APKPure and then verified locally:

- All 12 report package `com.exway.app`.
- All 12 verify against **the same signing certificate**, SHA-256
  `6cf6b0ab35a06f220a16587bcdddd9460b29bfb548d67c0bea8e63b405d7f4e4`
  (`CN=Android, OU=Android, O=Google Inc.`) — this is a Google Play app-signing key, and
  1.8.1 additionally carries a valid Play **source stamp**. These are the real Play Store
  binaries, not third-party repacks.
- `android/SHA256SUMS` records the hash of every file as committed.

Verify a download yourself:

```sh
cd archive/android
shasum -a 256 -c SHA256SUMS
$ANDROID_HOME/build-tools/35.0.0/apksigner verify --print-certs Exwayboard_1.8.1_vc38.apk
```

## Versions

**Start with 1.8.1** — it's the final release and the one the pairing steps in the root
README were written against. The older builds are here as fallbacks in case a particular
board firmware level behaves better with an earlier app.

| Version | Released | vCode | Format | minSdk | targetSdk | ABIs | Size |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [`1.3.2`](android/Exwayboard_1.3.2_vc7.apk) | 2018-10-30 | 7 | APK | 19 | 28 | armeabi, armeabi-v7a, x86 | 36.4 MB |
| [`1.4.2`](android/Exwayboard_1.4.2_vc12.apk) | 2019-03-25 | 12 | APK | 21 | 28 | armeabi, armeabi-v7a, x86 | 37.3 MB |
| [`1.5.0`](android/Exwayboard_1.5.0_vc18.xapk) | 2020-03-08 | 18 | XAPK | 21 | 29 | all | 43.2 MB |
| [`1.5.2`](android/Exwayboard_1.5.2_vc20.xapk) | 2020-04-20 | 20 | XAPK | 21 | 29 | all | 41.9 MB |
| [`1.5.4`](android/Exwayboard_1.5.4_vc22.xapk) | 2020-05-31 | 22 | XAPK | 21 | 29 | all | 42.1 MB |
| [`1.6.2`](android/Exwayboard_1.6.2_vc26.xapk) | 2020-10-19 | 26 | XAPK | 21 | 30 | all | 40.5 MB |
| [`1.6.3`](android/Exwayboard_1.6.3_vc27.xapk) | 2020-12-08 | 27 | XAPK | 21 | 30 | all | 40.6 MB |
| [`1.6.4`](android/Exwayboard_1.6.4_vc30.apk) | 2021-02-26 | 30 | APK | 21 | 30 | arm64-v8a, armeabi-v7a | 39.6 MB |
| [`1.7.1`](android/Exwayboard_1.7.1_vc33.apk) | 2021-09-29 | 33 | APK | 21 | 30 | arm64-v8a, armeabi-v7a | 40.2 MB |
| [`1.7.2`](android/Exwayboard_1.7.2_vc34.apk) | 2022-01-15 | 34 | APK | 21 | 31 | arm64-v8a, armeabi-v7a | 40.4 MB |
| [`1.8.0`](android/Exwayboard_1.8.0_vc37.apk) | 2022-05-26 | 37 | APK | 21 | 32 | arm64-v8a, armeabi-v7a | 40.9 MB |
| [`1.8.1`](android/Exwayboard_1.8.1_vc38.apk) | 2022-06-04 | 38 | APK | 21 | 32 | arm64-v8a, armeabi-v7a | 41.5 MB |

`targetSdk` matters on modern Android: builds targeting SDK ≤ 30 request the legacy
`BLUETOOTH`/`BLUETOOTH_ADMIN` permissions and lean on location access for BLE scanning,
so on Android 12+ you may need to grant **Location** as well as **Nearby devices**.
1.7.2 (SDK 31) and 1.8.x (SDK 32) declare `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` properly.

## Installing

**`.apk` files** — copy to the phone and open it, or:

```sh
adb install Exwayboard_1.8.1_vc38.apk
```

**`.xapk` files** (1.5.0–1.6.3) are not installable as-is. An XAPK is a ZIP holding the
base APK plus per-language and per-density split APKs. Unpack and install them together:

```sh
unzip Exwayboard_1.6.3_vc27.xapk -d xapk/
adb install-multiple xapk/com.exway.app.apk xapk/config.*.apk
```

You'll need "install from unknown sources" enabled for whichever app is doing the
installing. The 1.8.x builds are plain APKs, which is another reason to start there.

## Links

**Official**
- Exway app support page (the one that points R1/R2 owners here) — https://www.exwayboard.com/pages/smart-phone-enabled-app-exway-app
  - Wayback copy, 2025-09-12 — https://web.archive.org/web/20250912133505/https://www.exwayboard.com/pages/smart-phone-enabled-app-exway-app
- Exway Wave product page — https://www.exwayboard.com/products/exway-wave
- ExSkate app manual (newer app; for context, not this board) — https://manuals.plus/exway/exskate-app-manual

**App stores**
- Play Store, `com.exway.app` — **dead, HTTP 404** as of 2026-08-29: https://play.google.com/store/apps/details?id=com.exway.app
- Play Store, ExSkate `com.exwaydd.android` — https://play.google.com/store/apps/details?id=com.exwaydd.android
- iOS App Store, "Exwayboard, a smarter E-board" — **still live**, v1.8.1 (2022-05-24),
  bundle `com.sunto.exwayboard`, publisher Shenzhen SUNTO Technology Co., Ltd. —
  https://apps.apple.com/us/app/exwayboard-a-smarter-e-board/id1321723873

There is no way to archive the iOS build the way the APKs are archived here. If the App
Store listing ever disappears, an Android device is the fallback — which is the whole
reason this directory exists.

**Mirrors these came from** (all still live at time of archiving; treat as backups, not
sources of truth — verify against `SHA256SUMS` before installing anything from them)
- APKPure, all versions — https://apkpure.com/exwayboard/com.exway.app/versions
- APKPure, download page — https://apkpure.net/exwayboard/com.exway.app/download
- APKCombo, old versions — https://apkcombo.com/exwayboard/com.exway.app/old-versions/
- APK Support — https://apk.support/app/com.exway.app
- APKGK — https://apkgk.com/com.exway.app

### Re-acquiring a version

APKPure's direct endpoint takes the version code from the table above:

```sh
curl -L -A "Mozilla/5.0 (Linux; Android 12; Pixel 5)" \
  -e "https://apkpure.net/exwayboard/com.exway.app/download/1.8.1" \
  "https://d.apkpure.net/b/APK/com.exway.app?versionCode=38&nc=arm64-v8a%2Carmeabi-v7a&sv=21" \
  -o Exwayboard_1.8.1_vc38.apk
```

Downloads truncate silently often enough to matter — two of the twelve here did on the
first pass. The 302 redirect carries a `full_size=` parameter; check the byte count
against it, then check the hash against `SHA256SUMS`.

## Note on redistribution

These are unmodified copies of a delisted app, kept so a board that was legitimately
purchased stays usable. They are not modified, unlocked, or re-signed — the original
Google Play signing key still verifies on all twelve.
