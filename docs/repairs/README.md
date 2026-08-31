# Repairs

This board has been through **two separate incidents**, and it matters that they are not
run together:

1. **Water got into the battery** through a loose case seal, on the morning of Sunday
   23 August 2026, and corroded the BMS. No cells were ever replaced — see
   [the battery work](battery-repair.md).
2. **It was run over by a car** — a Camry, at 22:50 on Monday 24 August, a day and a half
   later. That bent both axles, the front badly. See [the car incident](car-incident.md).

The order matters: the water came first, and the board was **already apart for that repair**
when the car hit it. The waterproofing that follows is a response to the water, not the
car. Nothing connects the two faults, so this repo does not either.

## Read this first

**Damaged lithium-ion packs are genuinely dangerous, and impact damage is the worst kind
because most of it is invisible.** A cell that survived a crush event can look fine, hold
voltage, and charge normally for weeks before failing. Internal separator damage shows up
as self-discharge and heat, not as anything you can see from the outside.

Specifically:

- A cell that has been physically deformed should be retired, not reused, however good its
  voltage looks.
- Charging a damaged pack unattended, indoors, or near anything flammable is how a repair
  becomes a house fire.
- Sealing a pack for waterproofing without leaving a pressure path is its own hazard — a
  venting cell in a fully sealed enclosure turns the enclosure into the failure mode.
- Nickel strip, spot welding, and pack wiring carry enough current to weld tools to
  terminals and to cause serious burns. A shorted 10S pack does not trip anything; it just
  dumps.

**These documents describe what one owner did to one board.** They are not a certified
procedure, they have not been reviewed by anyone with a relevant qualification, and
following them is your own risk assessment to make. If you are not comfortable diagnosing
a damaged pack, the correct repair is a new pack.

Every document in this directory links back here rather than restating the above.

## Documents

| Document | What it covers | Status |
| --- | --- | --- |
| [The car incident](car-incident.md) | What happened, and the damage assessment that followed | Scaffold |
| [Battery repair](battery-repair.md) | Pack teardown, cell assessment, rebuild, first charge | Scaffold |
| [Battery waterproofing](battery-waterproofing.md) | Sealing the pack without trapping a vent path | Scaffold |
| [Board waterproofing](board-waterproofing.md) | Enclosure, ESC bay, connectors, drainage | Scaffold |

**Writing this up for other owners?** [docs/guides/](../guides/) holds the public-facing
versions — Part 1 covers [the battery](../guides/waterproofing-part-1-battery.md). Those
drop the evidence apparatus and are written for a stranger; keep the facts in sync with the
pages here.

Related: [BMS reverse engineering](../bms/README.md) — what the battery management board
actually does and reports, which is what made the repair diagnosable in the first place.
