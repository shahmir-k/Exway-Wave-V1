# Part 1: the battery — scaffold

Everything the repo has on record about the water damage and the pack coating, laid out in
post order so you don't have to hold it all in your head while writing.

- **On record** — verified from the repo. Facts, not phrasing. Rewrite freely.
- **Only you** — not written down anywhere. Prompts, not blanks to fill mechanically.
- **Photos** — what exists for that section.

Section order is a suggestion. Move or drop anything.

---

## 1. Opening

**On record**
- Ridden in the rain, morning of Sunday 23 Aug 2026.
- Water entered via a loose battery-case seal. Standing water found inside the enclosure.
- Pack dead by that afternoon: four LEDs chasing in a circle, no charge.
- Recovered over ~4 days. No cells replaced, nothing desoldered, no parts bought.
- Cell stack never opened. All work on the BMS side.

**Only you**
- Where you were riding, how wet it actually was.
- When you first noticed something wrong.
- Whether you suspected the seal before opening it or found it after.

**Photos** — `media/rides/wet-ride-01.jpg` … `-05.jpg` (board visibly wet, 09:38–09:41 that morning)

---

## 2. Safety

**On record**
- BMS **cannot be separated from the cell stack**. All work happens on a live pack.
- Therefore no wet cleaning: no baths, no ultrasonic, no rinsing.
- A shorted pack doesn't trip anything.
- Swollen / hot / deformed cells = different situation, not this repair.

**Only you**
- What precautions you actually took. Where you worked, what you had nearby.
- Anything that scared you or that you'd insist someone else do differently.

---

## 3. The finding — where the factory coating stops

**On record**
- Most of the BMS is conformal-coated from the factory.
- Two areas are **not**: the button/light daughterboard connector, and a bank of MOSFETs (counted as nine).
- Corrosion was found on **both**, and nowhere else recorded.
- Board marking: `GW0N-1-V08`, date code `2025/09/26`. No search results anywhere online.
- `IC1` is a 48-pin TQFP; marking not legible in any photo.

**Only you**
- What the corrosion actually looked like.
- Whether you spotted the coating boundary immediately or worked it out later.
- Whether the nine MOSFETs are one bank or split across charge/discharge.

**Photos** — `media/bms/bms-detail-ic1.jpg` (component side, MOSFET bank), `media/bms/bms-on-pack-02.jpg` (daughterboard connector)

**Gap** — no photograph of the corrosion exists, before or after cleaning.

---

## 4. The fault sequence

**On record** — five states, in order:

| # | Behaviour |
| --- | --- |
| 1 | Four LEDs chasing in a circle, continuous, unstoppable |
| 2 | No LED at all. Charger connected, no charge |
| 3 | Loop: charger red → **one** LED on → LED goes completely dark as charger turns green → LED cold-boots, charger red → repeat |
| 4 | Same loop, but **three** LEDs in sequence before each shutdown |
| 5 | Normal |

- State 3 detail on record: the LED went **completely dark** at the same instant the charger went green, then **cold-booted**. Not just a MOSFET opening — the controller was power-cycling.

**Only you**
- Roughly when each state started, and what you'd just done before it changed.
- Which state made you think it was recoverable.

**Photos** — `media/battery/bay-open-01.jpg` (status LED ring lit, bay open)

---

## 5. What was ruled out

**On record**
- **Discharge side fine** — pack installed on the board mid-fault, rode normally. Fault confined to charge path.
- **`470` inductor not the cause** — another published Wave BMS teardown blames a failed 47 µH inductor for the same symptom. Yours was checked: "it's not loose at all". Inspected, never measured.
- **BMS chip identity** — never resolved.
- **Not done deliberately:** `B−` to `P−` never shorted; pack never force-charged across raw cell terminals; no reset/wake pin touched; board not recoated while the fault was live.

**Only you**
- Why you ruled out the inductor by feel rather than measuring.
- Anything else you tested that isn't listed.

---

## 6. Cleaning — pass 1 (dry)

**On record**
- Clean, **dry** toothbrush on the two uncoated areas.
- Pack went state 1 → state 2 across this pass. Indicator died entirely.

**Only you**
- How aggressive you were, and whether you worried about the brush.
- Your reaction when it got worse.

---

## 7. Cleaning — pass 2 (solvent)

**On record**
- White film left on the MOSFETs that the brush didn't shift; "IPA is not cleaning properly".
- **99% IPA**, used sparingly, dried before reconnecting anything.
- Pack was not left cycling on the charger to dry — disconnected and left open between attempts.

**Only you**
- Drying time between each state, in hours. Airflow or desiccant?
- Did the white film ever fully come off, or was it still there when you coated over it?
- How you applied the IPA given you couldn't flood the board.

---

## 8. Recovery

**On record**
- Full recovery. Your words: "I have completely dried the board. All functionality is back to normal."
- In service since 28 Aug 2026.

**Only you**
- How long before you trusted it.
- First ride after.

---

## 9. The coating

**On record**
- **MG Chemicals 422C.** Acrylic–silicone blend, UL94 V-0, rated to 200 °C, 55 mL bottle.
- **UV indicator** — fluoresces under UV-A, so coverage can be checked; gaps show as dark patches.
- The blue in the photos is that indicator under sunlight, not the product colour and not corrosion.
- **Solderable-through and strippable** — unlike potting, doesn't make the board disposable.
- Applied with a **small brush**, not the aerosol.
- Surface prep: **99% IPA**.
- Coating went on **only after** state 5.

**Only you**
- Number of coats, time between them, total cure before it went back in.
- What you masked, and with what.
- Did you UV-check coverage afterwards, or assume it?
- Whether you coated the two factory-bare areas specifically, or the whole board.

**Photos** — `media/waterproofing/bms-coated-03.jpg` (UV fluorescing in sunlight), `-05.jpg` (coverage at connectors and cell-tap edge)

---

## 10. Still unknown

**On record**
- **Cell group voltages were never measured**, in any fault state. Contamination vs. a marginal cell group was never distinguished.
- Only electrical reading taken: **38 V**. Which terminal pair it came from wasn't recorded.
- Cell configuration: ESC label says DC 36 V, battery label says 42.5 V charge input → both divide by ten → 10S. But BMS cell-tap silkscreen only reads to `7P` in any photo.
- Charge-port daughterboard: three wires from the port to a small PCB glued to the casing, not connected to power. Function never determined.

**Only you**
- Whether you want this section in the post at all.
- Whether you've measured anything since.

---

## 11. Materials

| Item | Spec |
| --- | --- |
| MG Chemicals 422C | 55 mL bottle |
| 99% isopropyl alcohol | Delon, 473 mL |
| Small paint brush | ~6 mm, wooden handle |
| Toothbrush | clean, dry |
| Multimeter | — |

**Only you** — anything used that isn't listed. Cost, if you want it in.

---

## Reference

Full versions with evidence markers: [battery-repair.md](../repairs/battery-repair.md),
[battery-waterproofing.md](../repairs/battery-waterproofing.md),
[BMS notes](../bms/README.md).
