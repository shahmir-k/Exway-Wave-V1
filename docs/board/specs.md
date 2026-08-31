# This board

The specific Wave these documents describe. Kept separate from the general Wave material
so a reader can tell what is true of all Waves and what is true of this one.

## Identity

| Property | Value |
| --- | --- |
| Model | Exway Wave (V1) |
| Drivetrain | Riot belt |
| Wheels | 105 mm Exway Cloudwheels, orange |
| Acquired | 3 June 2026, used |
| FCC ID | `2APTF-W1R` (Wave Hub/Riot) |
| Remote | R2 generation — *unconfirmed* |
| Serial number | |

![The board as acquired, 3 June 2026](../../media/board/board-as-acquired-01.jpg)

> **TODO** — confirm the remote generation. It matters because it's the whole reason this
> board needs the archived app rather than ExSkate, and the claim currently rests on
> Exway's own R1/R2-vs-R3 support note rather than on reading the remote. Check the
> markings on the remote itself.

> **TODO** — serial number, and where it's located on the board.

## Configuration

| Property | Value | Source |
| --- | --- | --- |
| **ESC model** | **`HW9015-CNF581-WAVE`** | **confirmed** — ESC label |
| **ESC voltage** | **DC 36 V** | **confirmed** — ESC label |
| **ESC current** | **10 A × 2** (dual channel) | **confirmed** — ESC label |
| **Motor** | **`ST5230-V3L-70KV`** | **confirmed** — ESC label |
| **ESC built by** | Shenzhen ZYD Intelligent Technology Co., Ltd — `zydtech.com.cn` | **confirmed** — ESC label |
| **ESC production date** | 2021-08-31 (order `210828017`) | **confirmed** — ESC label |
| **Battery model** | **`W1`**, charge input **42.5 V** | **confirmed** — battery warning label |
| Truck angle | **45°**, moulded into the baseplate | **confirmed** — casting mark |
| Motor / ESC branding | "Powered By Hobbywing" printed on the motor pod, though the ESC label names ZYD as the manufacturer. `HW` in `HW9015` is consistent with a Hobbywing model number | observed in photo |
| Drive belt | **Continental Synchrobelt** | observed in photo |
| Regulatory markings | CE, FC, UN38.3 on the deck underside | observed in photo |
| Battery capacity | **99 Wh** (the repaired pack). The owner runs several 99 Wh packs; 180 Wh is a separate variant | **owner-reported, first-hand** |
| Cell marking | `INR21700-40E`, 3.6 V — 21700 format | observed on a pack barcode label |
| Pack barcode | `GW0N1226071P00046` | observed |
| ESC potting | **Potted from the factory**, electrolytics standing proud of the compound | observed |
| Deck | | TODO |
| Gearing / pulley ratio | | TODO |
| Weight as configured | | TODO |

![Rear motor pod showing the Hobbywing marking and the data-matrix label](../../media/board/motor-pod-label.jpg)

![Belt drivetrain — Continental Synchrobelt, and the orange kingpin bushing](../../media/board/drivetrain-belt.jpg)

> **TODO** — read the belt's printed tooth count and width off the belt itself and record
> it here. That single string is what lets anyone source a replacement, and Continental
> prints it along the back of the belt.

> **TODO** — the data-matrix label on the motor pod carries a part or batch number
> (partially legible as `...2021 V2`, `...22021 061`, `...22021 060`). Read it properly and
> record it, or decode the data matrix.

![The ESC label: HW9015-CNF581-WAVE, DC36V, 10A×2, motor ST5230-V3L-70KV, built 2021-08-31](../../media/esc/esc-04.jpg)

**Why the ESC model matters:** `HW9015` is the same controller family named in the app's
own firmware database, which is what ties this board to a specific firmware line — see
[the firmware archive](../../archive/firmware/README.md).

> **TODO** — fill the remaining rows from the manual once archived, and note anywhere this
> board deviates from stock, since it's been apart.

## Firmware

| Component | Version |
| --- | --- |
| ESC | |
| BMS | |
| Remote | |

> **TODO** — read these from the app while connected and record them here. This matters
> more than usual: [firmware updates can no longer be downloaded](../../archive/README.md)
> because Exway's API host is unreachable, so whatever versions this board is on now are
> very likely the versions it keeps. Recording them is the only way to know what was lost
> if the board is ever reset.

## Known failures on this board

| Symptom | Notes |
| --- | --- |
| **Rear light diffuser falls out** | Has happened unprompted. Being addressed with a retaining bead of silicone — [details](../repairs/board-waterproofing.md#the-rear-diffuser-is-doing-two-jobs) |
| Water ingress via a loose battery-case seal | 23 August 2026 — [details](../repairs/battery-repair.md) |
| Both truck axles bent | 24 August 2026, run over — [details](../repairs/car-incident.md) |

## Modifications

> **TODO** — running list of anything changed from stock, with dates. The crash repair and
> waterproofing work belong here as entries pointing at
> [the repair docs](../repairs/README.md).

## Service history

| Date | Work | Notes |
| --- | --- | --- |
| 2026-06-03 | Acquired used | Riot belt drivetrain, 105 mm Cloudwheels |
| 2026-08-23 (Sun), morning | **Water enters the battery case** via a loose seal | [Photographed wet at 09:41](../../media/rides/wet-ride-01.jpg) — [details](../repairs/battery-repair.md) |
| 2026-08-24 (Mon), 19:44 | BMS out on the bench for the water fault | [Photographed](../../media/bms/bms-on-pack-01.jpg) |
| 2026-08-24 (Mon), 22:50 | **Run over by a car** (Camry) | Both axles bent, front badly — [details](../repairs/car-incident.md) |
| 2026-08-24 (Mon), 23:18 | Scene photographed | [Image](../../media/incident/scene-2318.jpg) |
| 2026-08-27 | Pack recovered | [Bay open, powered](../../media/battery/bay-open-01.jpg) |
| 2026-08-28 | BMS recoated with MG Chemicals 422C | [Details](../repairs/battery-waterproofing.md) |

> **TODO** — backfill the crash, the pack rebuild, and the waterproofing passes with real
> dates.
