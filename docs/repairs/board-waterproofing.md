# Board waterproofing

> [Safety context](README.md#read-this-first). Less acute than the pack, but the ESC bay
> shares a compartment with high current.

Sealing the board itself — deck, electronics bay, connectors, and fasteners. This page also
holds the **materials list for the whole waterproofing project**, including the pack work
documented in [battery waterproofing](battery-waterproofing.md).

Status: materials and approach are settled and recorded here. The step-by-step procedure and
the verification results are not yet written up.

## Approach

Three separate barriers, doing different jobs:

1. **Coating the boards themselves** so that water reaching a PCB doesn't matter —
   [MG Chemicals 422C](battery-waterproofing.md) on the electronics.
2. **Sealing the deck's recessed wiring channel** from above, under the griptape, with
   waterproof patch tape. This is the ingress path most owners never think about: the
   recess where the ESC and battery wiring run is open to water coming through the deck.
3. **Sealing seams and connectors** with neutral-cure silicone and dielectric grease.

## Materials

Photographed in full, with part numbers where the packaging shows them.

![The complete materials layout alongside the stripped deck](../../media/materials/materials-01.jpg)

| Item | Spec as purchased | Purpose |
| --- | --- | --- |
| **Gorilla Waterproof Patch & Seal Tape** | Black, 10 ft / 3.04 m | Applied to the *top* of the deck under the griptape, over the recessed channel where the ESC and battery wiring runs |
| **Heat gun** | Jobmate | Lifting the griptape |
| **MG Chemicals 422C** | 55 mL bottle | UV-indicating conformal coating for the PCBs — see [battery waterproofing](battery-waterproofing.md) |
| **Small paint brush** | Wooden handle, ~6 mm | Brushing the coating on; more control than the aerosol |
| **GE Advanced Silicone 2** | Clear, 100% silicone, Window & Door, 298 mL cartridge | Sealing seams and joints. **Neutral-cure** — see the warning below |
| **Permatex Dielectric Grease** | 85 g, part **22064** | Packing connectors |
| **Permatex Threadlocker Orange** | 10 mL, part **25209**, high strength removable | Fasteners |
| **Permatex Threadlocker Blue** | 36 mL, part **24240**, medium strength | Fasteners where removable is preferred |
| **Sharpie oil-based paint marker** | White, fine, **1873937** | Marking |
| **99% isopropyl alcohol** | Delon, 473 mL | Surface prep before coating |
| **Caulking gun** | Standard cartridge gun | Applying the silicone |
| **Caulking tube caps** | SmartCap, 2-pack | Keeping the part-used cartridge usable — silicone skins over fast |
| **Screwdrivers, hex keys** | | Disassembly |

Two items here weren't in the original written list and are worth calling out, because both
are the kind of thing that only shows up once someone has actually done the job:

- **A white oil-based paint marker.** On a black board with dozens of near-identical black
  fasteners, marking orientation and position before things come apart is the difference
  between reassembly and a puzzle.
  > **TODO** — say what was actually marked with it.
- **Blue threadlocker as well as orange.** Orange (25209) is high-strength removable, blue
  (24240) medium-strength.
  > **TODO** — which fasteners got which, and why. Enclosure screws that will be opened
  > again want different treatment from structural ones.

![Threadlocker, heat gun and brush](../../media/materials/materials-05.jpg)

![Dielectric grease and the paint marker](../../media/materials/materials-12.jpg)

### Use neutral-cure silicone, not acetoxy

This is the one materials choice that will quietly ruin the job if you get it wrong.
**Acetoxy (acid-cure) silicone releases acetic acid as it cures** — that's the vinegar
smell. On a sealed enclosure full of copper, tinned pads and aluminium, that acid attacks
the very things you are trying to protect, and it keeps doing so while it cures. Neutral-cure
(oxime or alkoxy) silicone doesn't.

Read the tube. If it smells of vinegar, it's the wrong one.

## Deck and wiring channel

The Gorilla tape goes on the deck's top face, under the griptape, over the recessed channel
carrying the ESC and battery wiring. With the griptape off, the channel and its screwed-down
cover plates are fully exposed:

![The deck with griptape removed, showing the full length of the recessed wiring channel and its cover plates](../../media/deck/deck-01.jpg)

![One of the moulded channel covers lifted clear](../../media/deck/deck-08.jpg)

> **TODO** — the actual procedure:
> - Heat gun temperature and technique that lifted the griptape without damaging it or the
>   deck, and whether the original griptape was reusable or replaced
> - How the deck surface was prepared before taping (IPA? abrasion?)
> - Tape coverage — the channel only, or wider; how overlaps and edges were handled
> - Whether anything had to be disconnected first
> - How the griptape was re-laid and whether the tape shows through underfoot

## ESC bay

> **TODO** —
> - Whether the ESC was coated with 422C as well as the BMS, and whether it was removed
>   from the board to do it
> - What was masked — connectors, programming or debug headers, any MOSFET thermal path
> - **Thermal consequence**: coating and sealing both reduce heat shedding. Was any
>   temperature change observed afterwards, on the app telemetry or by touch after a hard
>   ride? This is the failure mode of a thorough waterproofing job and is worth an honest
>   answer either way.

## Connectors and pass-throughs

Dielectric grease displaces water and stops corrosion at contacts while staying
non-conductive, so it can be packed into a connector without bridging pins.

> **TODO** —
> - Which connectors were greased — phase wires, sensor cable, battery leads, charge port?
> - Whether the charge port was greased, sealed, capped, or left alone. It is usually the
>   worst ingress path on any e-board and deserves its own answer.
> - Where silicone was used as opposed to grease, and how the wire pass-throughs were
>   sealed specifically — usually the real leak path

## Fasteners

> **TODO** — which fasteners got threadlocker and at what torque, and whether the enclosure
> screws were included. Over-tightening a gasketed enclosure distorts it and creates the
> leak it was meant to prevent, so enclosure screws and structural screws want different
> treatment.

## Drainage

> **TODO** — the part most guides omit: water that gets in has to be able to leave. Are
> there drain paths, were any added, and where does water pool? Sealing every path *in*
> without leaving a path *out* turns an enclosure into a reservoir.

## Verification

> **TODO** — and be honest about the method. "Ridden in the rain and it was fine" is a
> legitimate answer and more useful than an unsupported IP claim:
> - Was it actually tested — hose, spray, submersion — or only ridden wet?
> - Conditions survived since, and over how long
> - Any ingress found on a later teardown

## What I'd do differently

> **TODO**
