# Battery waterproofing

> Read the [safety context](README.md#read-this-first) first — and note the specific
> warning there about sealing a pack without a pressure path.

Sealing the Wave pack against water without turning it into a pressure vessel.

## What the photos show

The BMS was photographed on 24 August with a bare black soldermask, and again on 28 August
with the whole board carrying an even blue-tinted, glossy film with white flow marks around
the connectors and tall components. That reads as a **conformal coating pass between the
two dates** — but that is an inference from the photographs, not something recorded at the
time.

![The coated BMS, removed from the pack](../../media/waterproofing/bms-coated-03.jpg)

![Coating detail around the connectors and cell-tap edge](../../media/waterproofing/bms-coated-05.jpg)

> **TODO** — confirm or correct the above, and name the product used. If it was a coating,
> the brand and chemistry (acrylic / silicone / urethane) is the single most useful fact on
> this page; if the blue is something else entirely, say so and this section gets rewritten.

## The constraint that shapes everything

A lithium cell that goes into thermal runaway vents gas, and it vents a lot of it. In an
open or loosely-sealed enclosure that gas escapes. In a fully sealed one it does not, and
the enclosure fails structurally instead — which is a substantially worse outcome than the
water ingress you were trying to prevent.

So the goal is never "airtight". It is water-resistant with a deliberate, protected
pressure path.

> **TODO** — how this was actually resolved on this pack. Specifically: was a vent membrane
> (Gore-type / ePTFE), a labyrinth path, or something else used? Or was the pack left
> deliberately imperfectly sealed, and if so where? This is the single most important
> decision on the page and a reader needs the real answer, including "I accepted the risk".

## Target

> **TODO** —
> - What level of protection was being aimed for (splash, rain, puddles, hosing) — in plain
>   terms, and an IP figure only if it was actually tested rather than assumed
> - What the failure was that motivated it — prior water ingress, or the crash exposing the
>   pack, or precaution

## Materials

> **TODO** — exact products, because this is where generic advice is useless:
> - Conformal coating (brand, type — acrylic / silicone / urethane) if used on the BMS
> - Potting compound if used, and where — noting that potting a BMS makes future repair
>   impossible, which is a real trade-off worth stating
> - Sealant / adhesive for the enclosure seam (brand, and whether it stays removable)
> - Gasket material and thickness
> - Cable gland or wire pass-through sealing method
> - Anything that was tried and rejected, and why

## Preparation

> **TODO** —
> - Cleaning and surface prep before anything was applied (isopropyl? what grade?)
> - What was masked off and must not be coated — connectors, balance headers, sense pads,
>   fuses, the vent path
> - Whether the pack was at a particular state of charge for the work

## Application

> **TODO** — the actual procedure, in order, with:
> - Where each material went and how thick
> - Cure time and conditions for each, and total elapsed time before reassembly
> - Anything that had to be done while something else was still wet
> - How the wire pass-throughs were sealed specifically — usually the real leak path

## Verification

> **TODO** — how it was confirmed to work, and be honest about the method:
> - Was it actually tested (submersion, spray, hose) or only ridden in the wet?
> - Any insulation resistance measurement before and after
> - How long it has held up, and through what conditions
> - Any ingress since

## What I would do differently

> **TODO** — including whether the vent decision would be made the same way again.
