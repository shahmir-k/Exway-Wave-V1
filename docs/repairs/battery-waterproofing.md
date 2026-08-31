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

**Answered by the owner's writeup** — all **owner-reported, first-hand**:

- **4–5 coats** on the BMS, brushed, built up to thick coverage over every component.
- **2 coats** on the button/light daughterboard.
- **30–60 minutes drying between coats.**
- Coverage was **checked** — under a UV light, or by taking the board into sunlight and
  looking for what fluoresces blue.
- Recoated **edge to edge**, over the factory coating as well, including wire solder points.

> **TODO** — masking is still unrecorded. The writeup describes coating edge to edge
> including solder points, but does not say what was kept clear. Given the connectors were
> later sealed with silicone and dielectric grease rather than coated, they were presumably
> masked or avoided — but that is an inference, not a statement.

## The unresolved question: pressure relief

A lithium cell in thermal runaway vents, and it vents a lot of gas. In an open or loosely
sealed enclosure that gas escapes. In a properly sealed one it does not, and the enclosure
fails structurally instead — a worse outcome than the water ingress being designed against.

Coating the BMS does not raise this problem at all; coating a board is not sealing a volume.
It becomes a live question only where **silicone is used to seal the pack or the enclosure
around it**, which is in the materials list.

**Answered, implicitly: the case was fully sealed.** The owner's procedure runs a silicone
bead around the whole case mating surface, seals every connector from inside and out, and
then tapes over the button. No vent or pressure path is described anywhere.

That is a legitimate engineering choice — the 99 Wh pack ships with *no* seal at all, so
this is strictly more protection than stock, and the enclosure is screwed rather than
bonded, which gives the fasteners a plausible relief path under pressure.

> **TODO** — state it deliberately rather than leaving it implied. If the screwed joint is
> being relied on as the relief path, say so; if the pack is genuinely airtight now, say
> that instead.

## Target

**What prompted it is now clear:** riding the 99 Wh pack in the rain, discovering it has no
seal, and having it fail. Not the crash.

**A note on the stock rating.** Exway markets the Wave as **IP55**, including the 99 Wh belt
models. The guide states the 99 Wh packs have no IP rating; the marketing says otherwise
while the teardown found no seal. Both can be true if the IP55 claim covers the assembled
board rather than the swappable pack in isolation — but the discrepancy is worth stating
precisely rather than either way round.

> **TODO** — what level of protection is being aimed for now, in plain terms. Quote an IP
> figure only if something is actually tested.

## Verification

> **TODO** — how it was confirmed to work:
> - UV check of coating coverage
> - Any insulation-resistance measurement before and after
> - What it has been ridden through since, and for how long
> - Any ingress found on a later teardown

## What I'd do differently

> **TODO**
