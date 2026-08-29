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
| Motor / ESC supplier | **Hobbywing** — "Powered By Hobbywing" is printed on the motor pod | observed in photo |
| Drive belt | **Continental Synchrobelt** | observed in photo |
| Regulatory markings | CE, FC, UN38.3 on the deck underside | observed in photo |
| Battery capacity | Stock Wave shipped as either **180 Wh** or **99 Wh**. **Which one is in this board is unrecorded** — and this is not merely a generic gap: the owner has at least three Wave packs, two of them described as 99 Wh and working, so "the Wave pack" is ambiguous here in a way it isn't for most owners | TODO |
| Motor spec (kV, power) | | TODO |
| ESC model | | TODO |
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
