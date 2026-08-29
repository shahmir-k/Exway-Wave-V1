# Media

Images referenced by the documentation.

All images here are **processed copies**: rotated upright, downscaled to 2000 px on the
long edge, and renamed to describe their subject. The originals came off the phone as
4000 × 3000 JPEGs with the subject lying sideways in the frame and **no EXIF orientation
tag**, so they needed a real pixel rotation rather than a metadata fix — anything that
reads EXIF, GitHub included, would have shown them on their side.

The unprocessed originals are in `photos/` at the repo root, which is **git-ignored**: 92 MB
of full-resolution files against 19 MB of processed ones, in a repo that is already large.
Keep a backup of `photos/` somewhere other than this working copy — it is not in version
control.

## Inventory

### `board/` — identification
| File | What it shows |
| --- | --- |
| `board-as-acquired-01.jpg`, `-02.jpg` | The board on the day it was bought, 3 June 2026 — undamaged baseline |
| `drivetrain-belt.jpg` | Belt drivetrain: Continental Synchrobelt, hanger, orange kingpin bushing |
| `motor-pod-label.jpg` | Rear motor pod: "Powered By Hobbywing", data-matrix label, CE/FC marks |

### `rides/` — context
| File | What it shows |
| --- | --- |
| `bike-path-01.jpg`, `-02.jpg` | The board on a bike path, 23 August 2026 |
| `wet-ride-01.jpg`, `-02.jpg` | Same day, board visibly wet — relevant to the waterproofing work |

### `battery/` — bay open
| File | What it shows |
| --- | --- |
| `bay-open-01.jpg` … `-05.jpg` | 27 August 2026. Board inverted, battery bay cover off, BMS in place on the pack, status LEDs lit. Best available views of the BMS silkscreen in situ |

### `bms/` — board detail
| File | What it shows |
| --- | --- |
| `bms-on-pack-01.jpg`, `-02.jpg` | 24 August 2026. BMS on the pack on a bench, connectors and LED daughterboard visible |
| `bms-detail-ic1.jpg` | Macro of the component side. `IC1` and the designator grid are visible; the chip marking is not legible |

### `waterproofing/` — coating
| File | What it shows |
| --- | --- |
| `bms-coated-01.jpg` … `-05.jpg` | 28 August 2026. BMS off the pack with an even blue film over the whole board — read as a conformal coating pass, [pending confirmation](../docs/repairs/battery-waterproofing.md) |

### `incident/`
| File | What it shows |
| --- | --- |
| `unidentified-01.jpg` | Unidentified, 24 August 2026, late evening. Kerb, grass, and part of the board or a wheel. [Needs a caption or deletion](../docs/repairs/car-incident.md#photos) |

## Conventions

- `<subject>-<detail>-<nn>.jpg`, lowercase, hyphenated. Sequence numbers keep a process in order.
- Reference images with a relative path and alt text describing **what the reader should be
  looking at**, not just a label.
- Downscale before committing. These are documentation photos, not prints.

## Shot list — still needed

In priority order:

1. **`IC1` square-on and in focus, marking legible.** The highest-value missing image in the
   repo. A readable part number on the BMS controller unlocks a public datasheet and
   converts most of the open questions in [the BMS notes](../docs/bms/README.md) into
   citations. The existing macro gets close and doesn't quite land it.
2. **The BMS underside.** Never photographed at all.
3. **The cell-tap edge, full length, in one frame,** so the tap count can be read off
   rather than inferred — this fixes the pack's series count.
4. **The balance connector with pin 1 identifiable** against a permanent board feature.
5. **Pack cell layout before disassembly** — arrangement and nickel routing.
6. **Crash damage**, if any images survive at all.
7. **Waterproofing process shots** — seams, glands, and whatever was decided about a vent path.

Items 1–4 can all be captured in a single session with the board in hand. Nothing in the
repo blocks on them; the documents reference them where they'd help and read correctly
without them.

## A note before this repo goes public

Some of these images carry more than the board. `board-as-acquired-*.jpg` shows a home
interior; `rides/*` shows an identifiable stretch of path and personal belongings; the
motor pod label carries what is probably a batch or serial number. None of it is dangerous,
but it is worth a deliberate look rather than a default, since publishing is hard to undo.
