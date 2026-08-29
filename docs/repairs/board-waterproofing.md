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

| Item | Purpose | Notes |
| --- | --- | --- |
| **Gorilla Waterproof Patch & Seal Tape** | Applied to the *top* of the deck, underneath the griptape, covering the recessed compartment where the ESC and battery wires connect | The barrier goes on the top surface, so water crossing the deck never reaches the channel |
| **Heat gun** | Lifting the griptape to get at the deck underneath | |
| **MG Chemicals 422C** | UV-reactive conformal coating for the PCBs | Acrylic–silicone blend, UL94 V-0, rated to 200 °C, fluoresces under UV-A. See [battery waterproofing](battery-waterproofing.md) |
| **Small paint brush** | Applying the coating by hand rather than aerosol | Gives control over what gets coated and what stays clear |
| **GE 100% Silicone 2 Advanced Window & Door** | Sealing seams and joints | Or any **neutral-cure** silicone — see the warning below |
| **Permatex Dielectric Marine Grease** | Packing connectors | Or ordinary dielectric grease |
| **Caulking dispenser** | Applying the silicone | |
| **Caulking tube plugs** | Keeping a part-used tube usable | Silicone skins over fast once opened |
| **Orange threadlocker** | Fasteners | Blue if orange isn't available |
| **99% IPA** | Surface prep before coating | The 99% grade matters; rubbing alcohol carries water and additives that leave residue |
| **Various screwdrivers** | Disassembly | |

### Use neutral-cure silicone, not acetoxy

This is the one materials choice that will quietly ruin the job if you get it wrong.
**Acetoxy (acid-cure) silicone releases acetic acid as it cures** — that's the vinegar
smell. On a sealed enclosure full of copper, tinned pads and aluminium, that acid attacks
the very things you are trying to protect, and it keeps doing so while it cures. Neutral-cure
(oxime or alkoxy) silicone doesn't.

Read the tube. If it smells of vinegar, it's the wrong one.

## Deck and wiring channel

The Gorilla tape goes on the deck's top face, under the griptape, over the recessed channel
carrying the ESC and battery wiring.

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
