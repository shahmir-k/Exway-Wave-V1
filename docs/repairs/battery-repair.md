# Battery repair

> **This is the dangerous one.** Read the [safety context](README.md#read-this-first)
> before anything else on this page.

Rebuilding the Wave pack after impact damage.

## Pack specification

Establish what you are working on before opening anything.

| Property | Value |
| --- | --- |
| Cell chemistry | |
| Cell format | |
| Configuration (S × P) | |
| Nominal voltage | |
| Capacity (Ah / Wh) | |
| Cell make and model | |
| Pack assembly | |

> **TODO** — fill from the pack label and/or teardown. Cell make and model matters most:
> it's what a reader needs to source matching replacements, and mixing cell models in a
> pack is a common way to ruin a rebuild.

## Tools and consumables

> **TODO** — the actual list used, not a generic one. Include:
> - Spot welder (make/model, and the energy setting that worked on this nickel)
> - Nickel strip dimensions and whether pure nickel or nickel-plated steel
> - Multimeter, and whether a cell tester / internal-resistance meter was used
> - Insulation materials: fish paper, kapton, heat shrink — sizes
> - Balance lead connector type and pinout
> - Anything that turned out to be essential but wasn't obvious up front

## Assessment before rebuilding

The step that decides whether the repair is safe at all.

> **TODO** — how each cell was judged:
> - Resting voltage per cell, and the spread across the pack
> - Whether internal resistance was measured, with what, and what the cutoff was
> - Self-discharge test: how long cells were rested and what drift was considered
>   disqualifying — this is the test that catches crush damage, so the method matters
> - Physical criteria for retiring a cell regardless of electrical results
> - How many cells were replaced out of how many

## Teardown

> **TODO** — the sequence, in enough detail to follow:
> - Getting the enclosure open without shorting anything
> - How the pack is held together and how it comes out
> - Where the BMS sits and how it's connected — cross-reference [the BMS notes](../bms/README.md)
> - Order of disconnection (balance leads vs. main leads — and why that order)
> - What is easy to damage on the way in

## Cell replacement

> **TODO** —
> - How the old cells were removed without damaging surviving nickel or neighbours
> - Where replacements were sourced, and how they were matched to the survivors
> - Whether replacements were capacity-tested before installation
> - Spot welding: settings, strip pattern, how weld quality was verified (pull test?)
> - Insulation and re-taping

## BMS reconnection and first power-up

> **TODO** —
> - Balance lead reconnection order, and how the pinout was confirmed before plugging in
>   (getting this wrong destroys BMSs — worth being explicit)
> - What the BMS did on first connection
> - Whether it needed any reset or wake procedure

## First charge

> **TODO** — the protocol used, which is the part a reader most needs:
> - Where it was charged and what precautions were taken
> - Charge current and whether it was reduced for the first cycle
> - How balance was monitored, and what the final cell spread was
> - How long the pack was watched, and for what
> - What would have triggered aborting

## Validation

> **TODO** — how the repair was confirmed good:
> - Capacity check against the original rating
> - Cell drift over the following days/weeks at rest
> - Temperature behaviour under load
> - Range achieved after the repair vs. before
> - How long it has been in service since, and any issues

## What I would do differently

> **TODO** — the most valuable section for anyone attempting this. Mistakes, wasted money,
> tools that should have been bought first, steps done in the wrong order.
