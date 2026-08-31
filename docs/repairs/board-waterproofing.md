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

## Lights, trucks and the tail guard

The trickiest part of the job, and the part with the most separate interfaces. The plan is
a thin bead of neutral-cure silicone at **every mating surface**, so nothing can get
underneath or between:

| Interface | Purpose |
| --- | --- |
| **Around the rear light diffuser** | Seal against water **and retain the diffuser** — see below |
| **Rear light module → rear truck / ESC** | Between the two faces, so dust, water and debris can't get in |
| **Front headlights → front truck** | Everything between the lights and the front truck |
| **Front truck → deck** | Around the contact patch |
| **Rear truck → deck** | Around the contact patch |
| **Front and rear lights → deck** | Around the contact patch |
| **Tail guard → deck** | Around the contact patch |

![The rear light housing, showing the mating face and the rubber bung](../../media/disassembly/disassembly-11.jpg)

![The deck-side mounting studs and light wiring the module seats onto](../../media/esc/esc-06.jpg)

### The rear diffuser is doing two jobs

**Known failure: the rear diffuser has fallen out on its own before.** That is worth
recording as a Wave failure mode in its own right — an owner who hasn't lost theirs yet
should know it can happen.

That makes this bead different from every other one on the list. Everywhere else, the
silicone is a **gasket** — it fills a gap between two clamped surfaces. Here it also has to
be an **adhesive**, holding a part in place that nothing else is retaining.

Two things follow:

- **Adhesion depends on what the diffuser is made of.** Neutral-cure silicone bonds well to
  glass, polycarbonate, acrylic, metal and most painted surfaces. It bonds *poorly* to
  polypropylene, polyethylene and acetal without a primer — it will look fine, then peel
  away as a strip later. If the diffuser is one of those, silicone alone will eventually
  repeat the original failure.
  > **TODO** — identify the diffuser material before committing. A recycling mark on the
  > inside face is the easy answer; otherwise, whether a test bead peels cleanly off a
  > hidden spot after curing tells you what you need to know.
- **Keep it off the optical face.** A bead around the perimeter only. Silicone on the light
  output surface scatters the beam and cannot be cleaned off afterwards without marking
  the diffuser.

### Bolted joints: let the bead squeeze out

For the truck-to-deck and module-to-truck faces, the bead is being compressed by fasteners.
The standard approach is a **formed-in-place gasket**: apply thin, assemble and torque
while the silicone is still wet, let it cure clamped, then trim the squeeze-out. That gives
a gasket which has conformed to both surfaces.

The alternative — curing first, then bolting down — leaves a bead that only touches the
high spots, and that also relaxes over time as the silicone takes a compression set, which
loosens the joint.

Thin genuinely matters here, and not only for neatness: a thick bead holds the parts proud
until it cures, which changes fastener preload and can leave a truck sitting on rubber
rather than on the deck.

**The photographs answer part of this.** The 30 August session shows a continuous
perimeter bead laid onto the mating faces *before* assembly — a formed-in-place gasket, not
a cured-then-bolted one:

![A continuous silicone bead around the ESC enclosure mating face, laid before assembly](../../media/waterproofing/silicone-13.jpg)

![The same approach on a light housing](../../media/waterproofing/silicone-60.jpg)

![Trim encased in clear silicone](../../media/waterproofing/silicone-84.jpg)

> **TODO** — the parts the photographs can't show: whether the fasteners were torqued while
> the silicone was still wet, how long it was left clamped, and whether anything was
> re-torqued after cure.

### The fastener holes are their own path

Sealing the perimeter of a truck baseplate stops water tracking in from the side. It does
nothing about water going straight down the **bolt holes**, which pass through the deck —
and on a maple-and-fibreglass deck, water in a bolt hole wicks into the core, where it does
not come out again.

> **TODO** — decide whether the mounting hardware itself gets sealed, and say so either
> way. This interacts with the threadlocker choice: sealant and threadlocker are both going
> on the same fasteners, and they have to be applied in an order that doesn't have one
> contaminating the other.

### This is a reversible job, if you keep it that way

Neutral-cure silicone peels off cured — that is why it's the right choice here over an
adhesive that would make the lights a one-time assembly. But every one of these joints will
need the old bead cleaned off before it can be resealed.

> **TODO** — note anywhere the bead ended up genuinely difficult to remove, so the next
> teardown knows what it's in for.

## ESC bay

**The ESC is already potted from the factory** — the PCB sits under black compound, with only
the tall electrolytics and the connectors standing proud
([photo](../../media/esc/esc-01.jpg)). That changes the job: the ESC needs its *enclosure and
connectors* sealed, not its board coated.

> **TODO** —
> - Whether anything was coated on the ESC side despite the potting, and whether it was
>   removed from the board to do it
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
