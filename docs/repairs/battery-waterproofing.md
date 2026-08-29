# Battery waterproofing

> Read the [safety context](README.md#read-this-first) first — and note the warning there
> about sealing a pack without a pressure path.

Protecting the pack electronics against water. The shared materials list for the whole
waterproofing project lives in [board waterproofing](board-waterproofing.md#materials).

## Why the board looks blue

The BMS photographs from 28 August show the board glowing an even blue. **That is the
coating fluorescing, not a blue-tinted product and not corrosion.**

The coating is **MG Chemicals 422C**, which carries a UV indicator so that coverage can be
checked under UV-A light — the standard way to verify you haven't missed a corner. The board
was photographed on a windowsill in direct sun, and the UV in sunlight was enough to set it
off.

![The coated BMS in sunlight — the blue is the coating's UV indicator fluorescing, not the colour of the coating](../../media/waterproofing/bms-coated-03.jpg)

![Coating coverage around the connectors and the cell-tap edge](../../media/waterproofing/bms-coated-05.jpg)

Useful as a technique in its own right: if you coat a board with 422C, you can audit your
own coverage by taking it into sunlight or under a UV torch. Gaps show up as dark patches.

## The coating

| Property | Value |
| --- | --- |
| Product | MG Chemicals 422C, UV-indicating conformal coating |
| Chemistry | Acrylic–silicone blend |
| Flammability | UL94 V-0 |
| Max service temperature | 200 °C |
| Applied with | Small paint brush, rather than the aerosol |
| Surface prep | 99% IPA |

Brushing rather than spraying is the right call for this job: it gives control over exactly
what gets coated, which matters on a board covered in connectors that must stay clean.

**It stays repairable.** 422C can be soldered through for rework, or removed with an
appropriate stripper. That is a real advantage over potting, which would have made the BMS
a disposable part — worth knowing before anyone reaches for epoxy on a board they may need
to fix later.

> **TODO** — the application detail: how many coats, drying time between them, total cure
> time before the board went back in, and whether coverage was actually checked under UV
> afterwards or just assumed.

> **TODO** — what was masked before coating. Connectors, the cell-tap pads, and any sense
> or programming points all need to stay clear, and this is the step where a coating job
> goes wrong. Name what was masked and with what.

## The unresolved question: pressure relief

A lithium cell in thermal runaway vents, and it vents a lot of gas. In an open or loosely
sealed enclosure that gas escapes. In a properly sealed one it does not, and the enclosure
fails structurally instead — a worse outcome than the water ingress being designed against.

Coating the BMS does not raise this problem at all; coating a board is not sealing a volume.
It becomes a live question only where **silicone is used to seal the pack or the enclosure
around it**, which is in the materials list.

> **TODO** — resolve this explicitly, because it is the most consequential decision on the
> page. Was the battery compartment sealed airtight with the silicone, or was a path left?
> A deliberate "I sealed it and accepted the risk" is a perfectly legitimate answer for a
> public document and more useful than silence — but it should be stated rather than left
> for a reader to assume either way.

## Target

> **TODO** — what level of protection was being aimed for, in plain terms (splash, rain,
> puddles, hosing). Quote an IP figure only if something was actually tested. Also: what
> prompted this — the crash exposing the pack, prior water ingress, or precaution?
> [The board was ridden in the wet on 23 August](../../media/rides/wet-ride-01.jpg), the day
> before the incident, which may or may not be related.

## Verification

> **TODO** — how it was confirmed to work:
> - UV check of coating coverage
> - Any insulation-resistance measurement before and after
> - What it has been ridden through since, and for how long
> - Any ingress found on a later teardown

## What I'd do differently

> **TODO**
