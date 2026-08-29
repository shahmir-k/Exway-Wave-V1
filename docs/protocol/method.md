# Method

How the protocol documentation was produced, so that every claim can be re-derived and
checked rather than taken on trust.

## Source artefact

All analysis targets the final release of the original app:

| | |
| --- | --- |
| File | [`archive/android/Exwayboard_1.8.1_vc38.apk`](../../archive/android/Exwayboard_1.8.1_vc38.apk) |
| Package | `com.exway.app` |
| Version | 1.8.1 (versionCode 38) |
| SHA-256 | `f672edf647788f1062733be3f62917b35c3bbaf3d51d16a8b5ca764f3467874e` |

Verify before analysing:

```sh
shasum -a 256 -c archive/android/SHA256SUMS
```

1.8.1 was chosen as the last version published, so it reflects the final state of the
protocol. Where an older archived build differs, that difference is worth noting rather
than assuming the newest is authoritative — older boards may speak an older dialect.

## Step 1 — UUID extraction (done)

No decompiler needed; the UUIDs are plain strings in the dex.

```sh
cd archive/android
APK=Exwayboard_1.8.1_vc38.apk
for d in $(unzip -l "$APK" | grep -oE 'classes[0-9]*\.dex'); do
  unzip -p "$APK" "$d" | strings -n 8
done | grep -oiE '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | sort -u
```

Output is recorded in [uuids.md](uuids.md). This step writes nothing to disk — `unzip -p`
streams to stdout.

## Step 2 — Decompilation (pending)

```sh
brew install jadx
jadx -d /tmp/exway-src archive/android/Exwayboard_1.8.1_vc38.apk
```

The app is only lightly obfuscated: Kotlin source filenames survive in the dex
(`Firmware.kt`, `Firmwares.kt`, `FirmwareFragment.kt`, `FirmwareListFragment.kt`,
`FirmwareAllFragment.kt`), so class and method names should largely be readable.

Decompiled output is deliberately **not** committed to this repo — it's derived, large, and
regenerable from the APK in one command. What gets committed is the analysis.

## Step 3 — Attribution

Every **confirmed** claim in [README.md](README.md) and [uuids.md](uuids.md) must name the
class or file it came from, recorded in the table below as findings land. A claim without
an entry here should be marked *inferred*, not *confirmed*.

| Claim | Source |
| --- | --- |
| CCCD `00002902` present → app subscribes to notifications | `classes*.dex` string extraction, Step 1 |
| UUID list is complete for the dex | Step 1 command above, exhaustive over all three dex files |

> **TODO (Phase B)** — extend this table as the decompiled source is read. One row per
> confirmed protocol claim.

## Known limits

- **Nothing here is hardware-verified.** The protocol is read out of an app, not observed
  on a wire. Reading how the app *intends* to talk to a board is not the same as observing
  what a board actually accepts.
- **Not every UUID in the dex belongs to Exway.** The app bundles Netty, a PDF renderer,
  and other libraries; some UUIDs will be theirs. Separating the two is part of Phase B.
- **Native code is unexamined.** The APK ships `libutil.so` alongside the PDF and GIF
  libraries. If any protocol logic — checksums, obfuscation, key derivation — lives in
  `libutil.so`, dex decompilation alone will not surface it. Worth a look before concluding
  the framing is fully understood.
