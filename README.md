# Exway Wave V1

An owner log for an Exway Wave V1 — and, increasingly, a reference for anyone else still
running one.

Exway has moved on from this generation. The app it needs was delisted, the support page
that points owners to that app points at a dead link, and parts of Exway's backend no
longer answer at all. Everything here is an attempt to make sure that a board which still
works fine doesn't become unusable because the software around it evaporated.

This board had water get into the battery one Sunday morning, and was run over by a car the
following night while still apart for that repair — two unrelated faults a day and a half
apart —
so a fair amount of what's here is teardown knowledge that isn't written down anywhere else
— including where Exway's factory conformal coating stops, which is exactly where this
pack corroded.

## Start here

| If you want to… | Go to |
| --- | --- |
| Get the app that actually works with this board | [The app archive](archive/README.md) |
| Get Wave firmware now that Exway's server is dead | [The firmware archive](archive/firmware/README.md) |
| Pair the board with an Android phone | [Pairing guide](docs/pairing.md) |
| Understand how the board talks over Bluetooth | [BLE protocol](docs/protocol/README.md) |
| Repair or waterproof a Wave | [Repairs](docs/repairs/README.md) |
| Follow a step-by-step waterproofing guide | [Guides](docs/guides/waterproofing-part-1-battery.md) |
| Know what's inside the battery | [BMS notes](docs/bms/README.md) |

## The board

Bought used on Wednesday 3 June 2026. Riot belt drivetrain, 105 mm orange Exway
Cloudwheels. Motor and ESC are Hobbywing; the drive belt is a Continental Synchrobelt.
Full detail in [docs/board/specs.md](docs/board/specs.md).

![The Exway Wave V1 this repo documents, on the day it was bought](media/board/board-as-acquired-01.jpg)

## What's here

### [archive/](archive/README.md) — preserved

All twelve releases of the original Exway Android app (`com.exway.app`), 1.3.2 through
1.8.1, with checksums and provenance. Every file verifies against Google Play's app-signing
key, so they're the genuine store binaries rather than mirror repacks.

**The short version for a Wave owner in a hurry:** you need
[1.8.1](archive/android/Exwayboard_1.8.1_vc38.apk). The app in the Play Store today is
ExSkate, which only supports R3 remotes and won't talk to this board.

[**archive/firmware/**](archive/firmware/README.md) holds 17 Wave firmware images, 2020 to
2022, including SE-02.01.12 — the last one Exway shipped. Exway's update server is dead,
but the firmware was never only on the server: it ships inside the app, and these were
extracted from the twelve archived APKs.

### [docs/](docs/) — written here

| Document | Covers | Status |
| --- | --- | --- |
| [Pairing](docs/pairing.md) | The Android pairing procedure that actually works | Working |
| [Board specs](docs/board/specs.md) | This board's identity, config, firmware, history | Good |
| [BLE protocol](docs/protocol/README.md) | Services, framing, commands, telemetry | In progress |
| [UUID map](docs/protocol/uuids.md) | Every BLE UUID in the app, with confidence markers | Partial |
| [Method](docs/protocol/method.md) | How the protocol work is done and re-checked | Working |
| [BMS](docs/bms/README.md) | Battery management board — identity, terminals, connectors | Partial |
| [Repairs](docs/repairs/README.md) | Crash damage, pack rebuild, waterproofing | In progress |
| [Guide: battery](docs/guides/waterproofing-part-1-battery.md) | Public write-up of the water-damage repair and pack coating | Draft |

The BMS is a `GW0N-1-V08`, date-coded `2025/09/26` — a part number that returns no results
anywhere on the open web, which is much of the reason these notes exist.

### [media/](media/README.md) — images

87 photographs spanning purchase, riding, the water fault, the crash, a full teardown and
the waterproofing materials — rotated upright and downscaled, with the camera originals
tracked alongside. Also a shot list of what's still missing.

## About the status labels

Several documents are marked **Scaffold**. They have complete structure and explicit
`TODO` markers naming each specific fact still needed, but the content is first-hand bench
knowledge that hasn't been written up yet. They're published in that state deliberately —
the structure is useful, and a visible gap is more honest than a page that reads as
finished while quietly omitting the part that matters.

Nothing in the repair or BMS documents is invented or researched from elsewhere. Facts read
off a photograph are marked **observed**, deductions are marked **inferred**, and where a
fact isn't there yet, it says so.

## Corrections

If something here is wrong — particularly in the protocol or BMS notes, where claims are
marked *confirmed* or *inferred* — open an issue. An inferred claim that turns out to be
wrong is expected; a confirmed one that's wrong is a bug worth knowing about.
