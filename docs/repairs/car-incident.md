# The car incident

> Safety context for everything that follows: [read this first](README.md#read-this-first).

The Wave was run over by a car. This page is the baseline the rest of the repair documents
build on: what is actually known about the event, what it did to the board, and what is
still open.

It is a short page, and deliberately so. **The contemporaneous record of the incident is
thin.** No damage photographs are known to exist, no measurements were written down at the
time, and the only surviving written account is a long assessment conversation the owner
had with ChatGPT while working out whether the board was safe to ride. That conversation is
about the trucks almost from end to end. Everything else — pack, ESC, motor, lights — it
never touches.

## Where the facts on this page come from

The account below is reconstructed from that assessment log. It is a flattened transcript
with no speaker labels and only approximate ordering, so two rules were applied while
writing this page:

1. **Only the owner's own statements are treated as facts about this board.** The
   assistant's explanations, load estimates, probability figures and recommendations are
   not evidence, and are not repeated here as though they were. Where the owner clearly
   acted on advice, that is recorded as a decision taken, not as instruction.
2. **Where it is unclear who said something, it is not asserted.** It is either left out or
   listed as an open question.

The log also contains a large amount of web search material the assistant pulled in —
Exway product pages, aluminium datasheets, and crash anecdotes about other boards from
Reddit and esk8 forums. **None of that is evidence about this board** and none of it is
reproduced here.

### Evidence markers

Same convention as [the BMS notes](../bms/README.md#evidence-status), with one addition:

- **confirmed** — read or measured off the physical board
- **observed** — legible in a photograph in [`media/`](../../media/)
- **reported** — stated by the owner in the assessment log, in their own words; not
  independently verified and not backed by a photograph
- **inferred** — deduced from context, not directly evidenced
- **TODO** — not established

Nothing on this page is **confirmed** or **observed**. That is the single most important
thing about it.

## What happened

| Fact | Status |
| --- | --- |
| The board was run over by a car | **reported** |
| The vehicle was a Toyota Camry | **reported** — the owner names it as a Camry throughout |
| The deck did not break | **reported** — the owner's question was *"why didn't the deck break when it got ran over?"*, so no fracture, but no inspection method was described |
| Date and time | TODO |
| Location, and how the board came to be under the vehicle | TODO |
| Whether the owner was riding it, near it, or elsewhere | TODO |
| Board orientation — wheels-down, wheels-up, or on edge | TODO |
| Where the tyre crossed the board | TODO |
| One pass or more, and whether it was dragged | TODO |

> **TODO** — pin down the date of the incident. It is not in the log, and it is the anchor
> the whole repo's timeline hangs off. See the timeline below for the range it can
> currently be narrowed to.

> **TODO** — record where the tyre crossed the board, relative to the front truck, the
> battery bay and the rear drivetrain. This is the highest-value missing fact on the page.
> The assistant asked for it twice and never got an answer, and without it the damage
> pattern cannot be interpreted: a tyre that crossed the front wheels explains a bent front
> axle and says nothing about the pack, whereas a tyre that crossed the battery bay means
> the opposite. The owner still knows this; nobody else ever will.

### Timeline

| Date | Event | Status |
| --- | --- | --- |
| 3 June 2026 | Board bought used | established elsewhere in the repo |
| **Sunday 23 August 2026, morning** | Water gets into the battery case. Photographed in the wet at 09:38 | reported |
| Monday 24 August 2026, 19:44–19:56 | BMS out of the board and on the bench — the *water* teardown, already under way | established from photo timestamps |
| **Monday 24 August 2026, 22:50** | **The board is run over by a car** | **confirmed** — photographs timestamped 22:50:01–22:50:08 |
| Monday 24 August 2026, 23:18:50 | [Photographed at the scene](#photos), 28 minutes later | established from photo timestamp |
| 27 August 2026 | Battery bay open, board powered, status LEDs lit | established elsewhere in the repo |
| 28 August 2026 | Conformal coating applied to the BMS | established elsewhere in the repo |

The incident date and time are **reported by the owner**: 22:50 on Monday 24 August 2026.

Two things follow that are easy to miss, and that the earlier drafts of this page got
backwards. **The water damage came first** — Sunday morning, a day and a half earlier — and
it is a completely separate fault, covered in [battery repair](battery-repair.md). And the
board was **already in pieces for that repair** when the car hit it: the BMS was
photographed on the bench at 19:44 that same Monday evening, three hours before.

> **TODO** — the obvious gap that creates: how was the board in a position to be run over
> at 22:50 when its BMS was on a bench at 19:44? Reassembled and ridden, or run over while
> parked, carried, or set down? The sequence is the one part of the narrative still missing.

![The board as acquired on 3 June 2026 — the undamaged baseline, before any of this](../../media/board/board-as-acquired-01.jpg)

![Sunday 23 August 2026, 09:41 — the board visibly wet on the morning the water got into the battery case](../../media/rides/wet-ride-01.jpg)

## Immediate state

**Nothing is recorded.** The log opens well after the event, with the board already in
hand and the owner asking whether it could plausibly have survived.

That absence is itself worth stating plainly, because it is what a reader arriving here
mid-incident most wants:

- Whether the board powered on afterwards — not recorded
- Whether the lights behaved normally — not recorded
- Any smell, heat, swelling or venting from the pack — not recorded
- Pack voltage at rest, then and later — not recorded
- Where the board was left to sit, and for how long — not recorded

One weak inference is available. Early in the log the owner asks whether the board is
*"more likely completely fine or damaged"*, and separately why the deck did not break. Both
questions only make sense if the board looked broadly intact when it was picked up. That is
**inferred** from the framing of the questions, and it is not a substitute for any of the
observations above.

> **TODO** — write down whatever is still remembered of the first hour: did it power on,
> did the lights come up normally, was there any heat or smell from the pack, and what was
> the resting pack voltage the first time it was measured. Approximate recollection,
> clearly labelled as recollection, is worth more here than a blank.

## Damage assessment

What survived a crush event is more useful to a reader than what broke, so each subsystem
is listed separately — including the ones nothing is known about.

The **Basis** column says how the conclusion was reached. "Looked fine", "measured fine"
and "was taken apart and found fine" are three different claims, and only the last two are
worth much.

| Subsystem | Damage | Still functional? | Basis |
| --- | --- | --- | --- |
| Deck | No fracture. Nothing recorded about cracks, stress whitening, delamination, or the truck mounting holes | Not recorded | Visual, in place — method not described. **reported** |
| Battery enclosure | — | — | TODO — never inspected in the log |
| Cells | — | — | TODO — see [battery repair](battery-repair.md) |
| BMS | — | — | TODO — the log never touches it |
| ESC | — | — | TODO |
| Motor / drivetrain | — | — | TODO |
| Front truck | Steel axle bent where it enters the hanger; roughly **3 mm out of position**; obvious whitening and fretting at the axle–hanger interface | No — treated as failed | Removed from the board and inspected off it. **reported** |
| Rear truck | Axle bent in the same way, less severely | Not recorded | Inspection method not described. **reported** |
| Baseplates / kingpins / mounting bolts | — | — | TODO |
| Wheels / bearings | — | — | TODO |
| Remote receiver | — | — | TODO |
| Lights | — | — | TODO |

> **TODO** — the deck row needs a real inspection, not a glance: the four truck mounting
> holes on each end checked for elongation and for cracks radiating out of them, the
> fibreglass checked for stress whitening, and the laminate checked for delamination at the
> edges. Any of those would change the conclusion from "did not break" to something useful.

> **TODO** — the battery enclosure row is answerable in about a minute and never was. Slide
> the pack out, put it on a known-flat surface, and record whether it rocks, bows or
> twists; then record whether it still slides into the rails and latches at the same
> position as before. That is the cheapest crush-damage check on the whole board.

> **TODO** — the ESC, motor, receiver and lights have never been assessed against the
> incident at all. Even "powers up and drives normally, tested on <date>" would be a real
> entry.

## The trucks

This is the only subsystem the log establishes anything about, and the way the assessment
went is worth recording, because the first answer was wrong.

The sequence, in the owner's own words:

1. The front trucks looked bent while the rear looked fine — *"why do my front trucks look
   bent but my rear ones seem fine"*.
2. The owner then doubted the observation entirely — *"what if im just seeing things, what
   if my front truck is actually not bent"*. At this stage the figure being discussed was
   about **2 mm**, judged with the truck still on the board.
3. The front truck came off. *"I have taken off my front truck and it is very obviously
   bent."*
4. The failure was located: *"steel axle is bent where it enters the hanger"*.
5. Extent and condition: *"very obvious whitening/fretting around the interface. Its bent
   like 3mm out of place."*
6. The rear truck was then inspected too: *"the rear axle is also bent the same way but not
   as severely"*.

Two things follow from that sequence, and both are about method rather than about this
board:

- **On the board, the front truck could not be called either way.** Bushing preload, hanger
  rotation and viewing angle all move an apparent 1–2 mm. It only became unambiguous once
  the truck was off.
- **The rear truck looked fine on the board and was not.** It was only caught because the
  front one was removed first and made the point that assembled inspection was not enough.

The figure changed from 2 mm to 3 mm between the on-board look and the off-board look. That
is consistent with the on-board figure having been an underestimate, but it is not evidence
of anything on its own, and **no measurement method or instrument is recorded for either
number**.

> **TODO** — re-measure both axles properly and record the method: wheels off, hanger off
> the baseplate, straightedge or calipers across the two bare axle shafts, taken at a stated
> distance from the hanger face and repeated with the hanger flipped. Record the numbers and
> the tool. The 3 mm on this page is currently an eyeball figure and should be labelled as
> one until it is replaced.

> **TODO** — photograph both hangers off the board, straight-on and from above, and get a
> macro of the whitening/fretting at the front axle–hanger interface. There is no image of
> the damage anywhere in this repo, and this is the one piece of it that still physically
> exists.

For context on what actually bent: Exway's Trist trucks pair a forged and CNC-machined
aluminium hanger with a steel axle, which is why the axle yields at the hanger face while
the hanger itself does not. That is **unverified** — it comes from Exway product pages cited
in the log, not from anything read off this board — and the corresponding part numbers
belong in [the board specs](../board/specs.md), not here.

## Decisions taken

Only two things in the log are actions rather than discussion:

- **The front truck was removed from the board and inspected off it**, after the on-board
  assessment proved inconclusive. That resolved the question.
- **The rear truck was then inspected as well**, rather than being assumed good because it
  looked good.

The advice the owner received was to replace both truck assemblies and not to attempt to
straighten either one. **Whether that was done is not recorded anywhere in this repo.** It
is advice received, not a fact about this board.

> **TODO** — record what actually happened to the trucks: replaced or not, with what,
> bought where, at what price, on what date. Then add the entry to the
> [service history](../board/specs.md#service-history). If the bent trucks are still on the
> board, that needs saying here explicitly and prominently, because it changes what this
> page means for anyone reading it as a repair record.

## Repair or replace

Not recorded. The log contains no cost figures the owner quoted, no availability check they
made, and no decision they reached — the price and stock information in it is all web search
material the assistant pulled in, and none of it is attributable to this repair.

> **TODO** — the inputs to the decision, as they actually were at the time: what a
> replacement Exway pack cost and whether one could still be bought; what a front and rear
> Trist assembly cost and whether they were in stock; what was judged salvageable; and why
> repair won. The [battery repair](battery-repair.md) is the outcome of half that decision
> and the reasoning behind it lives here.

## What this page does not establish

Collected in one place, because it is a long list and a reader should not have to assemble
it themselves:

- The date, time and location of the incident
- How the board came to be under the vehicle, and whether anyone was hurt
- The board's orientation and where the tyre crossed it
- Anything at all about the board's behaviour in the minutes and hours afterwards
- The condition of the pack, BMS, ESC, motor, receiver, lights, wheels or bearings as
  assessed against the incident
- Whether the trucks were replaced
- Any measurement taken with a stated instrument

## Photos

**No photographs of the damage are known to exist.** The visual record in this repo starts
at the teardown, three or four days later. That is a fact about this writeup rather than a
gap to leave a reader guessing about, and it is why so much of the page above is TODO.

The only photograph from the scene was taken at **23:18:50 on Monday 24 August 2026 — 28
minutes after the collision**. It is a flash exposure at night, which is why it reads as
daylight at first glance.

![The scene at 23:18 on 24 August 2026: the board's deck and one orange Cloudwheel on a pavement beside a grass verge](../../media/incident/scene-2318.jpg)

Visible: a grass verge, a concrete pavement, the deck, and one orange Cloudwheel. The blue
cylindrical object at the bottom of the frame is unidentified.

**The vehicle was also photographed, at 22:50:01–22:50:08** — four frames, within seconds of
the collision, showing a white Toyota Camry SE with its brake lights on. **That timestamp is
what upgrades the collision time on this page from reported to confirmed.**

Those four images are **not in this repo.** The licence plate and dealer frame are fully
legible in them, this repository is public, and publishing a third party's plate is not
something the record here requires — the timestamp does the evidential work on its own. They
were removed from the working tree and from git history before the first push, and are held
privately by the owner.

> **TODO** — say what this photograph was actually taken to record. It is the only image
> from the scene, and right now it documents *location* rather than *damage*: none of the
> bent-axle evidence described below is visible in it. Also identify the blue object.

> **TODO** — caption this or delete it. It is the only image in the repo that could be from
> the scene, and it is the only one that could pin down the incident location. The owner is
> the only person who can say what it is; failing that, say plainly that it is
> unidentifiable and leave it as a dated artefact.

> **TODO** — date [`media/board/drivetrain-belt.jpg`](../../media/board/drivetrain-belt.jpg).
> It shows the rear hanger and kingpin bushing. If it was taken after the incident it is the
> only existing image of a subsystem this page says was damaged; if before, it is a useful
> baseline. Undated, it is neither.

Photographs that do exist and bracket the incident:

- [The board as acquired](../../media/board/board-as-acquired-01.jpg), 3 June 2026 — the
  undamaged baseline
- [Riding, 23 August 2026](../../media/rides/wet-ride-01.jpg) — the day before, and notably
  in the wet
- [Battery bay open, 27 August 2026](../../media/battery/bay-open-01.jpg) — powered, with
  the status LEDs lit
