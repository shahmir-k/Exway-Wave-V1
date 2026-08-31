# BMS reverse engineering

What the Wave's battery management board is, what it does, and what it reports.

This exists because diagnosing a crash-damaged pack meant understanding the BMS rather
than trusting it — and because none of it is documented by Exway anywhere.

> Related: [battery repair](../repairs/battery-repair.md) is the practical work this
> informed. [The BLE protocol notes](../protocol/README.md) cover how pack data reaches the
> app, which is a separate hop — BMS to ESC to phone.

## Evidence status

Everything on this page is marked:

- **confirmed** — read directly off the physical board
- **observed** — legible in the photographs in [`media/bms/`](../../media/bms/) and
  [`media/battery/`](../../media/battery/); anyone can check it against the same images
- **inferred** — deduced from convention or context, not directly evidenced
- **TODO** — not yet established

Nothing here has been confirmed with a meter or a logic analyser yet — "confirmed" above
means someone read it off the board, not that it was electrically verified.

## Board identification

| Property | Value | Status |
| --- | --- | --- |
| Silkscreen ID | `GW0N-1-V08` | **confirmed** — read off the physical board |
| Assembly | The PCB **cannot be separated from the cell stack** | reported |
| Date code | `2025/09/26` | **confirmed** — read off the physical board |
| Form factor | Long, narrow PCB spanning the pack; sits on top of the cells in the deck bay | observed |
| Main IC | `IC1`, **48-pin TQFP**. Marking not legible — **it is under the factory conformal coating**, not merely a bad photo | **owner-reported, first-hand** |
| Fuse | **No permanent fuse found.** Owner's read: self-resetting fuse plus a logic shutdown | owner-reported; mechanism is their inference |
| Mounting | Integrated directly onto the pack. Most cell groups land straight on nickel tabs, a few join by wire, every joint covered in silicone | **owner-reported, first-hand** |
| Power devices | Bank of MOSFETs across the lower half of the board | observed |
| Bulk capacitors | Marked `3M2250 105°C`; smaller devices marked `3M2601` | observed |
| Inductor | Marked `470` | observed |
| Manufacturer | — | TODO |

![The BMS in place on top of the pack, board flipped and battery bay cover removed](../../media/battery/bay-open-03.jpg)

> **TODO** — `IC1` remains unidentified, and the reason is now known: **the marking sits
> under the factory conformal coating**, so no photograph will ever resolve it. Reading it
> means stripping coating off the chip face — worth doing only at a teardown where the board
> is already out, not for its own sake.

> **TODO** — the underside of the board has never been photographed. Worth doing at the
> next teardown.

> **Transcription warning.** This marking was read as `GWON-1-U08` from photographs before
> being corrected against the board. `O`/`0` and `U`/`V` are genuinely ambiguous in this
> silkscreen font — if you are searching for this part, try the variants.

## Factory conformal coating — and where it stops

**Most of this board is conformal-coated from the factory. Two areas are not:**

1. the button / status-LED daughterboard connector, and
2. a bank of **nine MOSFETs**.

Those two areas are exactly where corrosion was found after water entered the pack. That is
a design-level observation that applies to every Wave, not just this one, and it is the
whole justification for the [waterproofing work](../repairs/battery-waterproofing.md).

Status: **reported** by the owner from the board in hand. See
[battery repair](../repairs/battery-repair.md) for the full fault sequence.

## Terminals

Standard BMS nomenclature, all legible on the silkscreen:

| Label | Meaning | Status |
| --- | --- | --- |
| `B+` / `B-` | Battery side — connects to the cell stack | observed |
| `P+` / `P-` | Pack side — the load output, to the ESC | observed |
| `CH+` / `CH-` | Charge port, switched separately from the discharge path | observed |

A separate charge path (`CH±` distinct from `P±`) is worth noting: it means charge and
discharge MOSFETs are independently controlled, so the BMS can cut charging while still
allowing discharge, or the reverse. That is the mechanism behind most "it won't charge but
it still runs" faults — **inferred** from the terminal layout, not yet confirmed.

## Cell taps

Silkscreen labels of the form `nP` run along one edge of the board. `1P` through `7P` have
been read across the various photos, but no single photo shows the full run, so **the total
count is not established**.

**Two independent labels now put the pack at 10 series.** The ESC label reads **DC 36 V**
nominal, and the battery warning label gives a charge input of **42.5 V**. 36 V ÷ 10 =
3.6 V/cell nominal and 42.5 V ÷ 10 = 4.25 V/cell at full charge, both of which sit exactly
where a 10S lithium-ion pack should. No other series count fits both figures. That is
**inferred**, but from two labels that agree rather than from a forum post.

> **TODO** — count the tap pads on the physical board to turn that inference into a
> confirmation, and to reconcile it with the `nP` labels, which only read up to `7P` in the
> photographs. If the pack really is 10S, either the tap labelling doesn't run one-per-cell
> or there are pads not visible in any existing photo. That discrepancy is worth resolving
> rather than assuming one side is right.

> **TODO** — map tap label → physical cell group, and identify pin 1 of the balance
> connector against a permanent feature of the board. Reversing a balance connector
> destroys BMSs, so this needs to be unambiguous, not "left to right".

## Connectors

| Connector | Wires | Function | Status |
| --- | --- | --- | --- |
| White JST-style, ~6-way | 6× white ribbon | Cell sense / balance taps | inferred |
| White JST-style, small | Red, yellow, blue, purple, black | Comms and/or power to the ESC | inferred |
| 2-way to daughterboard | Black sheathed pair + signal | Status LED board | observed |
| Main leads | Heavy red and black, bullet/XT-style | `B±` and `P±` | observed |
| Charge port loom | 3 wires | Runs to a **small PCB glued to the case**, separate from the `CH±` pads; the three were reported as not connected to power | reported |

![Connector detail on the BMS, board still on the pack](../../media/bms/bms-on-pack-02.jpg)

> **TODO** — confirm each connector's function by continuity rather than by wire colour,
> and record the part numbers (JST PH/XH/SH pitch) so replacements can be sourced.

## Status LED board

A small daughterboard on a short loom carries the status LEDs — the ring that shows boot
mode during the [pairing procedure](../pairing.md). It is visibly lit amber in the
teardown photos with the pack connected, so it is powered directly from the BMS rather
than from the ESC.

![Status LED daughterboard, lit, with the battery bay open](../../media/battery/bay-open-01.jpg)

> **TODO** — decode the LED patterns: which colour and sequence corresponds to which state
> or fault. This connects directly to the light patterns documented in
> [pairing.md](../pairing.md), which were worked out from the outside; the LED board is the
> same information from the inside.

## Pack construction

| Property | Value | Status |
| --- | --- | --- |
| Outer wrap | Red PVC heat shrink | observed |
| Insulation | Green fish paper at the terminal end; yellow Kapton elsewhere | observed |
| Structure | Black moulded plastic cell holders / end caps | observed |
| Cell chemistry, format, model | — | TODO |
| Series | **10S** — 36 V nominal, 42.5 V charge | inferred from two agreeing labels |
| Parallel | — | TODO |
| Capacity (Ah / Wh) | Stock Wave was sold in 180 Wh and 99 Wh variants; which this is, is unrecorded | TODO |

## Protection thresholds

> **TODO** — measured or read out, and say which:
> - Overvoltage and undervoltage cutoffs per cell, with release thresholds
> - Overcurrent (discharge) threshold and delay
> - Short-circuit threshold
> - Charge and discharge temperature limits
> - Whether balancing is passive or active, when it starts, and at what current

## Communication interface

> **TODO** — the interesting part, and entirely unexplored:
> - Physical layer to the ESC — UART / I²C / SMBus / one-wire, and at what levels
> - How it was probed (instrument make and model)
> - Frame format: header, length, command, payload, checksum
> - Known commands and responses, with example captures as hex
> - What the BMS exposes: per-cell voltages, pack current, temperatures, state of charge,
>   cycle count, fault flags
>
> Cross-check against the [telemetry fields](../protocol/README.md#telemetry) once those are
> decoded — whatever the app displays about the pack has to originate here, so each side
> constrains the other.

## Fault behaviour

Two states are established:

- **Four LEDs chasing continuously around the ring, which cannot be stopped** — a fault
  state. Known in the community as the "ring of death". *(reported)*
- **A charge-cycle loop**: charger goes red → LED(s) come on → the LED goes **completely
  dark** as the charger turns green → the LED **cold-boots** as the charger turns red
  again. The indicator dying along with the charge path suggests the controller is
  power-cycling, not merely that the charge FET is opening. *(reported; the interpretation
  is inferred)*

> **TODO** — the rest of the picture:
> - Which faults latch and which self-clear
> - How a latched fault is cleared — charger connection, load removal, a specific sequence?
> - What the status LEDs do for each
> - Which fault the pack was throwing after the crash, and what cleared it

## Repair and coating notes

The board was subsequently coated with MG Chemicals 422C, a UV-indicating acrylic–silicone
conformal coating — see [battery waterproofing](../repairs/battery-waterproofing.md). The
coating is solderable-through and strippable, so it does not stand in the way of future
work on this board.

> **TODO** — a cheap way to narrow down `IC1` without reading the marking: if the analog
> front end is a SinoWealth SH367309, pin 29 is VSS; if it is a TI BQ76942/52, pin 17 is
> VSS. One continuity check to `B−` halves the shortlist.

> **Comparison point, not this board.** Another publicly circulating Wave BMS teardown
> shows PCB number `GW70SA20120100437` and attributes the same spinning-LED symptom to a
> failed 47 µH inductor. Different marking to ours, and on this board the inductor was
> inspected and ruled out by the owner — recorded here only so the two aren't confused.
