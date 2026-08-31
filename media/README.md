# Media

Images referenced by the documentation.

All images here are **processed copies**: downscaled to 2000 px on the long edge and renamed
to describe their subject. The **unmodified camera originals are tracked in `photos/`** at
the repo root — 92 MB of them — so nothing depends on this directory. `ORIGINALS.sha256`
records a checksum for every original as committed; verify with:

```sh
cd photos && shasum -a 256 -c ../media/ORIGINALS.sha256
```

### A note on orientation

The originals are 4000 × 3000 landscape buffers carrying **EXIF orientation 6** (rotate 90°
CW on display), which is why they look upright in Finder and on a phone. The copies here
have that rotation **baked into the pixels** and the orientation tag normalised to `1`, so
they are 1500 × 2000 portrait buffers that display upright in every renderer, including any
that ignores EXIF.

Do not "fix" these by rotating them again. If you re-derive this directory from `photos/`,
rotate 90° CW *and* reset the tag, or you will get a double rotation.

## Inventory

185 originals. The 30 August batch is the silicone waterproofing session; the 29 August
batch is the teardown that preceded it.

**Four photographs are deliberately absent from this repo.** The frames at 22:50:01–22:50:08
on 24 August show the vehicle involved in the collision, with its licence plate and dealer
frame fully legible. This repo is public and they identify a third party's vehicle, so they
were removed from the working tree *and from git history* before the first push. The owner
retains them privately. Their existence is recorded here, and on
[the incident page](../docs/repairs/car-incident.md#photos), because they are what confirms
the collision time — but the images themselves are not published.

### `board/` — identification
| File | What it shows |
| --- | --- |
| `board-as-acquired-01.jpg`, `-02.jpg` | The board on the day it was bought, 3 June 2026 — undamaged baseline |
| `drivetrain-belt.jpg` | Belt drivetrain: Continental Synchrobelt, hanger, orange kingpin bushing |
| `motor-pod-label.jpg` | Rear motor pod: "Powered By Hobbywing", data-matrix label, CE/FC marks |

### `rides/` — context
| File | What it shows |
| --- | --- |
| `bike-path-01.jpg`, `-02.jpg` | The board on a bike path, Sunday 23 August 2026, 09:38 |
| `wet-ride-01.jpg` … `-05.jpg` | 09:38–09:41 the same morning, board visibly wet. **This is the morning water got into the battery case** — not incidental context |

### `battery/` — bay open
| File | What it shows |
| --- | --- |
| `bay-open-01.jpg` … `-05.jpg` | 27 August 2026. Board inverted, battery bay cover off, BMS in place on the pack, status LEDs lit. Best available views of the BMS silkscreen in situ |

### `bms/` — board detail
| File | What it shows |
| --- | --- |
| `bms-on-pack-01.jpg`, `-02.jpg` | 24 August 2026. BMS on the pack on a bench, connectors and LED daughterboard visible |
| `bms-detail-ic1.jpg` | Macro of the component side. `IC1` and the designator grid are visible; the chip marking is not legible |

### `waterproofing/` — coating and sealing
| File | What it shows |
| --- | --- |
| `bms-coated-01.jpg` … `-05.jpg` | 28 August 2026. BMS coated with MG Chemicals 422C. The blue glow is the coating's **UV indicator fluorescing in direct sunlight** on a windowsill — not the colour of the product. [Details](../docs/repairs/battery-waterproofing.md#why-the-board-looks-blue) |
| `silicone-01.jpg` … `-84.jpg` | 30 August 17:02 → 31 August 00:32. **The silicone session.** Perimeter beads on the ESC enclosure mating face, the battery contact block and both light housings; the Gorilla Patch & Seal roll; and trim pieces encased in clear silicone. [Details](../docs/repairs/board-waterproofing.md#lights-trucks-and-the-tail-guard) |

### `incident/`
| File | What it shows |
| --- | --- |
| `scene-2318.jpg`, `scene-2318-01.jpg`, `-02.jpg` | **The scene.** 23:18:50 on Monday 24 August 2026 — 28 minutes after the board was run over. Night flash exposure, which is why it reads as daylight. Deck and one Cloudwheel on a pavement beside a grass verge. [Context](../docs/repairs/car-incident.md#photos) |

### `disassembly/` — full teardown, 29 August 2026
26 images, 20:31–21:50. Drivetrain and truck removal, the sensor/phase cable break, fastener
organisation, battery contacts and warning label, and the pack lifted clear of the deck.

### `deck/` — griptape off
10 images, 20:51–20:54. The deck's top face with the griptape removed, showing the full
recessed wiring channel and its screwed-down cover plates — the surface the
[Gorilla tape](../docs/repairs/board-waterproofing.md#deck-and-wiring-channel) targets.

### `esc/` — ESC and drivetrain enclosure
17 images, 21:22–22:30. The ESC bay opened, the enclosure internals, the battery contact
block, the circular motor connectors, and **`esc-04.jpg` — the ESC label**, which carries
the model, voltage, current and motor part numbers now recorded in
[board specs](../docs/board/specs.md).

### `materials/` — waterproofing supplies
12 images, 20:42–20:43. Everything laid out beside the stripped deck, plus close-ups with
part numbers legible. Catalogued in
[board waterproofing](../docs/repairs/board-waterproofing.md#materials).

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
3. **The cell-tap edge, full length, in one frame.** The ESC and battery labels now put the
   pack at 10S, but the tap labels only read to `7P` in any photo — that discrepancy needs
   a single frame of the full edge to resolve.
4. **The balance connector with pin 1 identifiable** against a permanent board feature.
5. **Pack cell layout before disassembly** — arrangement and nickel routing.
6. **Crash damage.** The one scene photograph records location, not damage — none of the
   bent-axle evidence is visible in it. Photographs of the bent axles, ideally against a
   straightedge, would be the single most useful addition to
   [the incident page](../docs/repairs/car-incident.md).
7. **Waterproofing process shots** — seams, glands, and whatever was decided about a vent path.

Items 1–4 can all be captured in a single session with the board in hand. Nothing in the
repo blocks on them; the documents reference them where they'd help and read correctly
without them.

## Before this repo goes public

Some of these images carry more than the board. `board-as-acquired-*.jpg` shows a home
interior; `rides/*` shows an identifiable stretch of path and personal belongings; the
motor pod label carries what is probably a batch or serial number. None of it is dangerous,
but it is worth a deliberate look rather than a default, since publishing is hard to undo.
