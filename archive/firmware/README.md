# Firmware archive

**The Wave's firmware was never only on Exway's server. It shipped inside the app.**

This started as an attempt to recover firmware from a dead endpoint. It turned out not to
be necessary: every release of the Exway Android app carries the board firmware for every
supported model as a blob in a bundled SQLite database. The twelve app versions
[archived here](../README.md) therefore contain **17 distinct Wave firmware images**
spanning 2020 to 2022, and they are extractable offline, today, with no server involved.

Archived 2026-08-29.

## The endpoint really is gone

For the record, since this was the original question:

| Check | Result |
| --- | --- |
| `api.exwayboard.com` DNS | Resolves to `139.196.150.219` (Alibaba Cloud) |
| HTTPS (443) | Times out |
| HTTP (80) | Connection fails on every path tried |
| Wayback Machine | Three captures, all from January 2018: `/`, `/favicon.ico`, `/robots.txt`. No firmware URLs, no API responses |

So there is nothing to recover from the network side, and no archived copy of the API to
replay. The in-app update button cannot work again for anyone.

## Where the firmware actually lives

Each APK contains `assets/<model>.db3` — a SQLite database per board model (`wave`,
`atlas`, `flex`, `flexSe`, `x1`, `x1max`, `x1pro`). `wave.db3` has a `software` table:

```
software(key, version, beta, prodution, controller_key, settings_group_key,
         splash_key, width, height, tab_order, bootloader, bootloader_version)
```

The `bootloader` column is a BLOB, and it holds the firmware image.

**The column name is misleading — it is not just a bootloader.** SE-02.01.09, .10, .11 and
.12 all declare the same `bootloader_version` of `BOOT-V1.1.3`, yet all four blobs are
byte-different. The blob tracks the `version` field, not the `bootloader_version` field, so
it is the per-version application image (or a combined boot + application image).

The sibling `assets/wave.xml` carries the release notes the app displayed for the current
version, which is how the firmware lines below can be attributed with confidence.

## The three firmware lines

`wave.db3` carries three, against three Hobbywing controllers — consistent with the
"Powered By Hobbywing" marking on [this board's motor pod](../../media/board/motor-pod-label.jpg).

| Line | Controller | Role |
| --- | --- | --- |
| **SE** | `HW9015_YT1_V1.2` | **The Wave ESC.** `wave.xml` states `<EscModel>Exway Wave</EscModel>` alongside `<Version>SE 02.01.12</Version>` — confirmed, not inferred |
| HB | `HW9015_V1.1` | Same controller family, different revision. Plausibly the hub-motor variant, but that remains a guess |
| SR | `HW6119_YT3_V1.2` | **Ruled out for this board** — a different controller family entirely |

**Corroborated from the hardware.** This board's ESC label reads
**`HW9015-CNF581-WAVE`**, so the board carries an `HW9015`-family controller. That matches
the controllers behind the **SE** and **HB** lines and **excludes `SR` / `HW6119`
outright** — which removes six of the seventeen archived images from consideration in one
step. Combined with `wave.xml` naming SE as the Wave's ESC firmware, **SE-02.01.12 is the
image that corresponds to this board.**

![The ESC label naming HW9015-CNF581-WAVE](../../media/esc/esc-04.jpg)

> **TODO** — separate SE from HB definitively. Both are `HW9015`; the difference is the
> `_YT1_V1.2` vs `_V1.1` revision suffix, and nothing yet read off this board distinguishes
> them. `wave.xml` pointing at SE is good evidence but is metadata, not a hardware match.
> Flashing the wrong one of the two is the remaining risk.

## Wave ESC release history

Reconstructed from `assets/wave.xml` across the archived app versions. Text is Exway's own,
verbatim.

| Firmware | Dated | Shipped in app | Release notes |
| --- | --- | --- | --- |
| SE-02.01.03 | 2020-01-03 | 1.5.0 | *(none recorded)* |
| SE-02.01.04 | — | 1.5.0 | *(not the current version in that release)* |
| SE-02.01.06 | 2020-04-09 | 1.5.2, 1.5.4 | Optimize remote rescue |
| SE-02.01.09 | 2020-10-10 | 1.6.2 | Optimize known bugs; optimize the security protection mechanism |
| SE-02.01.09 | 2020-10-10 | 1.6.3 | Optimizing early warning interface |
| SE-02.01.10 | 2020-11-28 | 1.6.4 | Optimizing early warning interface; optimized electric quantity calculation |
| SE-02.01.11 | 2021-04-19 | 1.7.1 | Fixed power display BUG; optimize remote control Settings |
| SE-02.01.12 | 2021-12-01 | 1.7.2 | Optimize disconnection protection mechanism; optimize the overtemperature warning value |
| SE-02.01.12 | 2022-03-15 | 1.8.0, 1.8.1 | *(same text, date changed)* |

Two inconsistencies in Exway's own metadata, noted rather than smoothed over: SE-02.01.09
carries different release notes in 1.6.2 and 1.6.3, and SE-02.01.12 is dated differently in
1.7.2 than in 1.8.x. The blobs themselves are identical within each of those pairs.

**SE-02.01.12 is the last Wave ESC firmware Exway ever shipped.**

## The catch: the images are encrypted

Every blob is uniform high-entropy data — 8.00 bits per byte, no vector table, no strings,
no recognisable header. They are encrypted or compressed, not raw flash images.

It is not trivial obfuscation. XORing consecutive versions against each other (SE-02.01.12
against .11, .11 against .10, and so on) leaves maximum entropy with a longest zero-run of
2 bytes, so there is no shared fixed keystream to cancel out — each image is independently
keyed, or the scheme carries a per-image nonce.

What that does and doesn't mean:

- **It does not necessarily block flashing.** If the app streams the blob to the board and
  the ESC bootloader decrypts it, then the encrypted blob is exactly what goes over the
  wire, and these files are sufficient. That is the likely design.
- **It does block inspection.** Nobody can audit, diff, or modify these images without the
  scheme.

> **TODO** — settle this by decompiling the OTA path, which is the
> [protocol work](../../docs/protocol/README.md). The specific question: does the app
> transform the blob before writing it to the `FEE9` characteristic, or pass it through?
> `libutil.so` is the prime suspect if any transformation happens — it is the one bundled
> native library with no obvious third-party origin.

## Contents

17 images, 1.7 MB total, in [`wave/`](wave/). Named `<version>_<controller>.bin`.
`MANIFEST.tsv` maps each to its size, SHA-256, and every app version that shipped it.
`SHA256SUMS` verifies the directory:

```sh
cd archive/firmware/wave && shasum -a 256 -c SHA256SUMS
```

One oddity the manifest records: **SR-00.02.02 exists as two different images** — app 1.5.0
shipped 87,044 bytes, apps 1.5.2/1.5.4 shipped 87,078 bytes, both under the same version
string. The second is suffixed `_alt2`.

## Reproducing this

```sh
# pull the model database out of any archived APK
unzip -p archive/android/Exwayboard_1.8.1_vc38.apk assets/wave.db3 > /tmp/wave.db3

# what firmware does it carry?
sqlite3 /tmp/wave.db3 \
  "SELECT s.version, s.bootloader_version, c.name, length(s.bootloader)
     FROM software s JOIN controller c ON c.key = s.controller_key;"

# extract one image
sqlite3 /tmp/wave.db3 \
  "SELECT writefile('/tmp/SE-02.01.12.bin', bootloader)
     FROM software WHERE version = 'SE-02.01.12';"
```

The same approach works for the other models' databases, which are archived in the APKs but
not extracted here — this repo is about the Wave.

## Before flashing anything

Nothing here has been written to a board. Recovering an image is not the same as knowing it
is safe to apply, and this board's ESC firmware cannot be re-downloaded if a flash goes
wrong.

> **TODO** — record which firmware version this board currently reports, before any of this
> is acted on. See [board specs](../../docs/board/specs.md). If it is already on
> SE-02.01.12 there is nothing to gain from flashing, and everything to lose.
