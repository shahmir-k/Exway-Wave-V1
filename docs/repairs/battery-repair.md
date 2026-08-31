# Battery repair

> **This is the dangerous one.** Read the [safety context](README.md#read-this-first)
> before anything else on this page.

A pack that took water, moved through four distinct fault states over about four days, and
then came back. No cells were replaced and the cell stack was never taken apart — the work
was all on the BMS side.

## Where this comes from, and what that limits

This page is reconstructed from a single source: a long troubleshooting conversation the
owner had with ChatGPT between roughly 24 and 28 August 2026. Nothing was written down at
the time in any other form.

**The photographic record starts after the repair had already begun.** The corrosion was
cleaned off before the first bench photographs were taken on the evening of 24 August, so no
image of it exists or can exist. Every photograph of this board shows it post-cleaning.
**owner-reported, first-hand.**

Two consequences a reader should hold on to:

- The **facts** below are the owner's own observations, as reported in that conversation.
  Nobody else checked them, and most were reported hours or days after the fact.
- That conversation also contains a large volume of generic advice, chip-identification
  guesswork, and safety boilerplate. **None of that is evidence and almost none of it
  appears here.** Where the owner acted on a suggestion, this page records what was done —
  not what was recommended, and not the reasoning offered for it.

### Evidence markers

Same convention as [the BMS notes](../bms/README.md#evidence-status), with one addition:

- **confirmed** — read directly off the physical board
- **observed** — legible in the photographs under [`media/`](../../media/)
- **reported** — stated by the owner in the troubleshooting log, not independently verified
- **inferred** — deduced from context, not directly evidenced
- **TODO** — not established

Almost everything on this page is **reported**. Only one electrical measurement exists in
the entire record.

## This was not the crash repair

The [repairs index](README.md) frames this directory around the board being run over by a
car. **The troubleshooting log contains no mention of a car, a crash, an impact, or
deformation of anything.** The fault it documents is water intrusion on the **morning of Sunday 23 August 2026**,
[photographed in the wet that morning](../../media/rides/wet-ride-01.jpg).

**Corrected by the owner's own writeup:** the earlier version of this page said the water
got in through a *loose* case seal. It didn't. The 99 Wh pack **has no seal at all** — the
owner's words: "it has NO SEAL whatsoever and is fully exposed to any water that gets behind
the battery." That is a design characteristic of the 99 Wh pack, not a fault on this one.
See [the guide](../guides/waterproofing-part-1-battery.md). **owner-reported, first-hand.**

That does not mean the two are unrelated — a crush event is an obvious way for a case seal
to end up loose — but the connection is not made anywhere in the source, so it is not made
here.

> **TODO** — establish whether the loose battery-case seal was caused by the car incident
> or predated it, and whether the pack described on this page is the same pack the
> [car incident](car-incident.md) damaged. The owner had at least three Wave packs in
> circulation at the time.

## Pack specification

| Property | Value | Status |
| --- | --- | --- |
| Cell chemistry | — | TODO |
| Cell format | — | TODO |
| Configuration (S × P) | — | TODO — the BMS cell-tap count is [still uncounted](../bms/README.md#cell-taps) |
| Nominal voltage | — | TODO |
| Capacity (Wh) | **99 Wh** | **owner-reported, first-hand** |
| Cell marking | `INR21700-40E`, 3.6 V — 21700 format | **observed** on a cell barcode label in [`silicone-05.jpg`](../../media/waterproofing/silicone-05.jpg) |
| Pack barcode | `GW0N1226071P00046` — note the `GW0N` prefix, shared with the BMS silkscreen | **observed**, same photo |

The conversation proceeded throughout on the assumption that this is a 10-series pack at
36 V nominal. **That figure came from a web search, not from the board**, and this repo has
not confirmed a series count from either the cell taps or a measurement. Treat every
per-cell number derived from it as unverified.

**Resolved: this is a 99 Wh pack.**

> **TODO — and it got harder, not easier.** The cell marking `INR21700-40E` implies roughly
> 4.0 Ah at 3.6 V, about 14.4 Wh per cell. 99 Wh ÷ 14.4 Wh ≈ 7 cells, which would make this
> a **7S1P** pack — and that fits the BMS cell-tap silkscreen, which only ever reads `1P`
> through `7P`. But it does **not** fit the 38 V measurement (a 7S pack tops out at 29.4 V),
> nor the ESC label's DC 36 V, nor the 42.5 V charge input. Three data points now point at
> 10S and two point at 7S. This needs one measurement across `B+`/`B−` on a known-full pack
> to settle, and nothing should be built on either figure until then.

## The fault sequence

The single most useful thing in the record. Five distinct states, in order:

| # | State | Reported behaviour |
| --- | --- | --- |
| 1 | Original fault | The four battery LEDs chased continuously in a circle and would not stop, whatever was done |
| 2 | After first cleaning | No battery LED at all. Charger connected, but the pack would not take charge |
| 3 | After ~24 h drying | Charging in a loop: charger red → **one** of four LEDs on → a few seconds → LED goes completely dark and charger goes green → a few seconds → LED cold-boots, charger red → repeat |
| 4 | Later the same day | Same loop, but **three** LEDs now came up in sequence instead of one before each shutdown |
| 5 | After further cleaning and drying | "All functionality is back to normal" |

All five are **reported**.

State 3 is worth reading carefully, because the owner was explicit about a detail that
distinguishes two very different faults: the battery LED went **completely dark** at the
same moment the charger went green, and then **cold-booted** on the next cycle. A charge
MOSFET simply opening on a protection threshold would not take the indicator down with it.

![The status LED ring on its daughterboard, lit, with the battery bay open — this is the indicator whose behaviour defines every state in the table above](../../media/battery/bay-open-01.jpg)

## Opening the pack

Little of the mechanical process was recorded. What is established:

- The battery case seal was **found loose** before the pack was opened; that is what
  prompted opening it. **reported**
- There was **standing water inside the enclosure**. **reported**
- The **BMS PCB could not be separated from the cell stack.** Every cleaning operation on
  this page was performed with the board still attached to a live cell stack. **reported**
- **Why:** the BMS is integrated directly onto the pack. A few cell groups join by wire, but
  most connect straight to the nickel tabs, and every joint is covered in silicone.
  **owner-reported, first-hand**
- Case opens by removing **44 screws** and light prying — no seal to cut. The pack sits on
  foam and is held at four corners by screws with washers; the **washers** do the retaining.
  Connectors are held by very long screws: power and comms go in first, then the USB
  connector on top, sharing mounting screws on each side. **owner-reported, first-hand**
- **No permanent fuse found on the BMS.** The owner's read is a self-resetting fuse plus a
  logic shutdown, reasoning from Exway support telling other owners to leave a faulted pack
  for 24 hours. **owner-reported; the mechanism is explicitly their inference, not measured**

> **TODO** — the actual teardown sequence: how the case opens, what holds the pack, how the
> BMS is fixed to it, and *why* the board cannot be separated from the cells. That last one
> is the load-bearing fact — it is the reason a wet-clean was never an option here, and the
> next person reading this needs to know whether it is a design constraint or a
> tooling problem.

> **TODO** — where the water was actually sitting inside the enclosure, and where it got in.
> "The seal was loose" is not yet a located leak path.

## What the factory did and did not coat

The most transferable finding on this page, and the one that explains the failure:

> Most of the BMS board is covered in conformal coating. The places not coated are the
> connector for the button and light daughterboard, and 9 MOSFETs.

**reported.** Corrosion was found on both of those uncoated areas.

**Refined by the owner's own writeup, and it weakens the clean version of this claim:**
there were *also* places where the factory coating had not sealed properly, and corrosion
got under it there too. So the honest statement is not "it failed exactly where the coating
stopped" but "it failed where the coating was absent **or imperfect**". The corrosion was
the classic green typical of water-damaged electronics. **owner-reported, first-hand.**

![Macro of the BMS component side — the MOSFET bank is the lower part of the board, and it is the area that was left uncoated from the factory](../../media/bms/bms-detail-ic1.jpg)

![The daughterboard connector on the BMS, the other uncoated area where corrosion was found](../../media/bms/bms-on-pack-02.jpg)

This is also the direct reason for the [waterproofing work](battery-waterproofing.md) that
followed: the board was later coated in full, including the two areas Exway left bare.

> **TODO** — count the MOSFETs on the physical board and confirm the figure of nine, and
> record whether all nine sit in one bank or split between charge and discharge paths. The
> BMS has [a separate switched charge path](../bms/README.md#terminals), so the split
> matters.

> **TODO** — photograph the uncoated regions and the coating boundary at the next teardown.
> No image of the corrosion, before or after cleaning, exists anywhere in this repo.

## Cleaning

Two passes, in this order.

**Corrected by the owner's own writeup.** The log-derived account was a dry brush pass
followed by sparing IPA. First-hand, the method was different, and the two should not be
confused:

> "I used a clean toothbrush and 99% IPA. I would flood the BMS lightly with IPA and brush
> away any corrosions. Making sure that the IPA is applied in a way to wash away any pieces
> of corrosion and not just leave it on top of the BMS."

**The load-bearing detail is the MOSFETs.** Removing the visible corrosion was not enough —
the pack stayed dead until the owner had cleaned *underneath* the MOSFETs repeatedly. Only
once that residue came out did the board start working, at which point it lit up and began
charging, then bootlooped on a charge fault until further cleaning and full drying.
**owner-reported, first-hand.**

That reframes the fault. It was not surface corrosion; it was contamination trapped under
the packages. Which is why it took several passes, and why it appeared to get worse before
it got better.

For the record, the superseded log-derived version read: a first dry-toothbrush pass on the
two uncoated areas (state 1 → state 2), then a second pass with 99% IPA after a white film
was found on the MOSFETs that "IPA is not cleaning properly".


Two constraints shaped this, both worth stating because they are what a reader will hit too:

- The board could not be de-energised, so **no water-based cleaning was possible** and the
  volume of solvent had to stay small. The approach taken was to clean sparingly and let it
  dry, rather than to flood the board.
- The pack was **not left cycling on the charger as a way of drying it out**. It was
  disconnected and left open to dry between attempts.

> **TODO** — how long the board was actually left to dry between states 2, 3, 4 and 5, in
> hours, and whether any airflow or desiccant was used. The record says "24 hours" once,
> as a plan rather than as a log entry.

> **TODO** — whether the white film on the MOSFETs was ever fully removed, or whether it
> was still present when the board was recoated. If it was coated over, that is a
> latent problem and this page should say so.

## The one measurement

**38 V**, **reported**.

That is the entire electrical record. It was given in reply to a request for two figures —
the raw cell stack at `B+`/`B−` and the protected output at `P+`/`P−` — and only one number
came back, so **which terminal pair it belongs to is not established.** Everything
afterwards proceeded as though it were the raw stack.

Meter access was intermittent throughout; long stretches of the log are the owner reasoning
about what to do *when* a meter was next available.

> **TODO** — the resting voltage of each cell group, and the spread across the pack. This
> was requested repeatedly and **never once measured**, at any point, in any state. It is
> the single largest hole in this record: without it, the difference between "the BMS was
> confused by contamination" and "one cell group was genuinely at its overvoltage limit"
> was never settled, and the pack is back in service with that unresolved.

> **TODO** — `B+`/`B−` and `P+`/`P−` measured as a pair, so the 38 V figure can be
> attributed retrospectively.

## What was ruled out, and how

- **Discharge path — healthy.** The pack was installed on the board mid-fault and
  everything worked normally. **reported.** This is what confined the fault to the charge
  side.
- **The pack reached full charge anyway.** Left connected through the state-3/4 cycling, it
  eventually charged completely, one short burst at a time. **reported.** Worth being clear
  that this is not evidence the cycling was benign — it only means each red interval was
  putting energy in.
- **The `470` inductor — not the fault.** A published teardown of another Wave BMS blames a
  failed 47 µH inductor for the same symptom, and the owner checked theirs directly:
  "it's not loose at all". **reported.** Note that the [inductor marked
  `470`](../bms/README.md#board-identification) on this board was only inspected, never
  measured.
- **The BMS chip identity — unresolved.** A long stretch of the log is spent trying to name
  the analog front end from photographs. It reached a shortlist and no further; the `IC1`
  marking is [still unread](../bms/README.md). Nothing on this page depends on it.

> **TODO** — the same-charger control test. The owner had two working Wave packs available
> and the obvious test was to charge one with the same charger to clear or convict the
> charger. **The log never records it being run.** It costs five minutes and would still be
> worth doing.

## The charge port daughterboard

An open thread that never closed. **reported:**

- The charging port has **three cables** running to a **small PCB glued to the casing**.
- Those three wires are **not connected to power**.

The board's function was never determined. Nothing was measured on it, and no photograph of
it exists.

> **TODO** — photograph both sides of the charge-port daughterboard and the mating socket,
> count the contacts in the charge port itself, and trace where each of the three wires
> goes. If it is a passive ID or thermistor network the charger interrogates, that is a
> plausible charge-side fault mechanism that was raised and then dropped.

## Things deliberately not done

Recorded because they were live options at the time and a reader will consider them too:

- **`B−` to `P−` was not shorted**, and the pack was **not force-charged across the raw
  cell terminals**, despite both being proposed. Either bypasses the protection stage on a
  pack whose switching circuitry was known to be corroded.
- **No reset or wake pin on the BMS controller was touched.** Once the pack started waking
  itself on charger insertion (state 3), a forced reset had nothing left to fix.
- **The board was not recoated while the fault was still present.** Coating went on only
  after state 5.

## Outcome

The pack recovered. In the owner's words: **"I have completely dried the board. All
functionality is back to normal."** It was then coated twice with MG Chemicals 422C — see
[battery waterproofing](battery-waterproofing.md) for the coating work and
[`media/waterproofing/`](../../media/waterproofing/) for the photographs.

The honest reading of that is: **the fault behaved exactly like contamination drying out.**
It progressed monotonically toward normal — continuous fault animation, then dead, then
booting for seconds, then booting further, then normal — across successive cleaning and
drying passes, with no component replaced and no repair made to anything. Nothing was ever
measured that would distinguish that from a marginal cell group that happened to settle.

## Validation

> **TODO** — the whole section, and it matters more than usual because the repair was never
> diagnosed, only survived:
> - Cell-group spread at rest, now, weeks after the repair — the measurement that would
>   retire the unresolved question above
> - Whether the charge cycle has ever recurred, and under what conditions
> - Range achieved after the repair against range before it
> - Pack temperature under load and during a full charge
> - How many charge cycles and how many kilometres it has done since 28 August 2026

## What would be done differently

> **TODO** — the owner's own retrospective, which the source does not contain. At minimum,
> whether having a meter on hand from the first hour would have shortened this from four
> days to one, and whether the dry-brush-first order was the right one.
