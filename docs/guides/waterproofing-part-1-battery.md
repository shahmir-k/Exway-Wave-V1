# Waterproofing the Exway Wave V1 — Part 1: the battery

*Draft of a Reddit post. Also lives in this repo as documentation — see
[posting notes](#posting-notes) at the end for what to change before it goes up.*

---

## Water killed my Wave battery, and it failed in exactly the spot Exway didn't coat

I rode my Wave V1 in the rain one Sunday morning. By that afternoon the battery was dead —
four LEDs chasing in a circle, forever, no charge, no response.

I got it back. No cells replaced, nothing desoldered, no parts bought. What I found on the
way is the part worth your time:

**Exway conformal-coats almost the whole BMS at the factory — but not two areas. Mine
corroded on exactly those two areas and nowhere else.**

If you own a Wave and ride it anywhere near water, that's the thing to take away. The rest
of this post is what happened, how I recovered it, and how I've since coated it so it
doesn't happen again.

This is Part 1 of a series. Part 2 covers the deck, ESC bay, lights and trucks.

---

## Read this before you open anything

Damaged lithium packs are genuinely dangerous, and impact or water damage is the worst kind
because most of it is invisible.

- **The BMS on the Wave pack cannot be separated from the cell stack.** I tried. That means
  every single thing I describe below was done with the board still physically attached to a
  live 10S pack. There is no "unplug it and work on the bench" option here.
- Because of that, **there is no wet cleaning.** No isopropyl baths, no ultrasonic, no
  rinsing. You clean sparingly and you let it dry.
- A shorted pack doesn't trip anything. It just dumps. Watch what your tools touch.
- If your pack is swollen, hot, smells, or has visibly deformed cells — stop. That is not
  this repair. That is a new pack.

I am not an electrical engineer. This is what worked on one board. Your risk assessment is
your own.

---

## The failure: where Exway's coating stops

Most of the Wave BMS comes conformal-coated from the factory. Two areas don't:

1. **the connector for the button / light daughterboard**, and
2. **a bank of MOSFETs** — I counted nine.

Both of those had corrosion on them. Nothing else on the board did.

That's not bad luck, that's a design boundary. Water got in, sat on the only two exposed
areas, and killed the charge side. If you're going to preventively coat anything on your
Wave, coat those two.

![The BMS component side — the MOSFET bank is the lower half of the board](../../media/bms/bms-detail-ic1.jpg)

![The daughterboard connector, the other uncoated area](../../media/bms/bms-on-pack-02.jpg)

**Board marking, for anyone searching:** `GW0N-1-V08`, date code `2025/09/26`. That returns
zero results anywhere online, which is roughly why I wrote this up.

---

## How it failed, step by step

The fault moved through five distinct states over about four days. If yours is doing one of
these, this table might save you some panic:

| State | What it did | What it meant |
| --- | --- | --- |
| 1 | Four battery LEDs chasing in a circle, continuously, unstoppable | The original fault. Some people call it the "ring of death" |
| 2 | No LED at all. Charger connected, no charge | After my first cleaning pass. Looked worse. Wasn't. |
| 3 | Loop: charger red → **one** LED on → LED goes **completely dark** as charger turns green → LED **cold-boots**, charger red → repeat | Progress |
| 4 | Same loop, but **three** LEDs coming up in sequence before each shutdown | More progress |
| 5 | Normal | Done |

State 3 is the interesting one. The LED went **completely dark** at the same instant the
charger went green, then **cold-booted** on the next cycle. A charge MOSFET just opening on
a protection threshold wouldn't take the indicator down with it — the whole controller was
power-cycling.

**Important context so nobody over-reads this:** the states progressed monotonically toward
normal across successive cleaning and drying passes, with nothing replaced and nothing
repaired. That is exactly what contamination drying out looks like. It is *also* not
distinguishable from a marginal cell group settling down — see the honesty section below.

---

## The repair

### What I could rule out immediately

The **discharge side was fine the whole time.** I put the pack on the board mid-fault and it
rode normally. That confined everything to the charge path.

There's a published teardown of another Wave BMS blaming a failed 47 µH inductor for the
same spinning-LED symptom. Mine has a `470` inductor in the same place, so I checked it —
it's not loose, and it wasn't my problem. Worth checking, not worth assuming.

### Pass 1 — dry mechanical

Clean, **dry** toothbrush. Worked the visible corrosion off the two uncoated areas.

Pack went from state 1 to state 2 — the indicator died entirely. That looks like you've made
it worse. Keep going.

### Pass 2 — solvent

There was a white film left on the MOSFETs that the brush didn't shift. **99% isopropyl
alcohol**, sparingly, then dried before reconnecting anything.

The 99% grade matters. Drugstore rubbing alcohol is mostly water with additives that leave a
residue, which is the opposite of what you want on a board you can't rinse.

**[FILL BEFORE POSTING: how long you actually left it drying between each state — hours, and
whether you used any airflow or desiccant. The record says "24 hours" once as a plan, not as
a log.]**

**[FILL BEFORE POSTING: whether that white film ever fully came off the MOSFETs, or whether
it was still there when you coated over it. If it was coated over, say so — it's a latent
problem and people should know.]**

### The result

Fully recovered. All functionality back to normal, and it's been in service since.

---

## Then I coated it properly

Once it was working — **and only once it was working** — I coated the board, including the
two areas Exway left bare.

**MG Chemicals 422C.** Acrylic–silicone blend, UL94 V-0, rated to 200 °C.

Two reasons I picked it over anything else:

**It has a UV indicator.** It fluoresces under UV-A, so you can check your own coverage
instead of guessing. Take it into sunlight or hit it with a UV torch and any gap shows up as
a dark patch. This is genuinely the best part — coating a board blind is how you miss a
corner and repeat the failure.

![The coated board in sunlight. The blue glow is the UV indicator fluorescing — that's not the colour of the product, and it's not corrosion](../../media/waterproofing/bms-coated-03.jpg)

**It stays repairable.** 422C can be soldered through for rework or removed with a stripper.
If you pot a BMS in epoxy you've made it a disposable part. Don't do that to a board you may
need to fix.

**Applied with a small brush, not the aerosol.** The board is covered in connectors that
have to stay clean, and a brush gives you control the spray can doesn't.

**Surface prep: 99% IPA**, same bottle as the cleaning.

**[FILL BEFORE POSTING: how many coats, how long between them, and total cure time before it
went back in the board.]**

**[FILL BEFORE POSTING: what you masked off before coating — the connectors, the cell-tap
pads, any sense points. This is the step where a coating job goes wrong, and it's the most
useful paragraph you can write here.]**

**[FILL BEFORE POSTING: did you actually UV-check the coverage afterwards, or assume it?]**

---

## One thing I want to be straight about

**I never measured the individual cell group voltages.** Not once, in any fault state.

So I can't actually prove what was wrong. "Contamination on the charge circuitry, cleaned
off" fits every observation I have. So does "one cell group was sitting at its overvoltage
limit and settled." The pack is back in service with that unresolved, and I'd rather say so
than write this up as a clean diagnosis it isn't.

The only electrical reading I ever took was **38 V**, and I didn't record which terminal
pair it came from.

If you're doing this repair: **get a multimeter on the balance taps before you touch
anything.** It's the measurement I skipped and the one that would have actually answered the
question. Learn from that rather than from my LED table.

---

## Materials

| Item | Spec | What for |
| --- | --- | --- |
| MG Chemicals 422C | 55 mL bottle | Conformal coating, UV indicator |
| 99% isopropyl alcohol | Delon, 473 mL | Cleaning and surface prep |
| Small paint brush | ~6 mm, wooden handle | Applying the coating |
| Toothbrush | Clean, dry | First cleaning pass |
| Multimeter | — | The thing I should have used more |

---

## Open questions I'd take answers on

- **What is the actual cell configuration?** The ESC label says DC 36 V and the battery label
  gives 42.5 V charge input, which both divide cleanly by ten and by nothing else — so 10S.
  But the cell-tap silkscreen on the BMS only reads up to `7P` in any photo I have. If you've
  counted the taps on yours, I'd like to know.
- **What is `IC1`?** 48-pin TQFP, marking not legible in any photo I've taken. A part number
  there would unlock a datasheet and make all of this a lot less guesswork.
- **What is the charge-port daughterboard for?** Three wires from the charge port to a small
  PCB glued to the casing, and those three aren't connected to power. Never worked out what
  it does.

---

## Posting notes

*Not part of the Reddit post — delete this section before posting.*

**Before you post:**

1. Resolve every `[FILL BEFORE POSTING: ...]` block above. There are six. Each one is a
   fact only you have.
2. Images don't work as repo-relative paths on Reddit. Upload them and either use a gallery
   post or link an album. Suggested order and captions:
   - `media/bms/bms-detail-ic1.jpg` — "BMS component side. MOSFET bank is the lower half — uncoated from the factory."
   - `media/bms/bms-on-pack-02.jpg` — "The daughterboard connector, the other uncoated area."
   - `media/battery/bay-open-01.jpg` — "Status LED ring, lit, battery bay open."
   - `media/waterproofing/bms-coated-03.jpg` — "Coated with 422C, in sunlight. The blue is the UV indicator, not the product colour."
   - `media/waterproofing/bms-coated-05.jpg` — "Coverage around the connectors and cell-tap edge."
3. **There is no photograph of the corrosion itself**, before or after cleaning. That is the
   weakest point of the post — it's the whole premise and there's no picture of it. Consider
   saying so explicitly rather than letting someone notice.
4. Suggested subreddits: r/ElectricSkateboarding, r/eskate. Check each one's self-promo and
   image rules first.
5. Suggested title: *"PSA for Exway Wave owners: the factory conformal coating stops in two
   places, and that's exactly where mine corroded"* — leads with the transferable finding
   rather than with your repair.

**Repo cross-references:** this guide is the public-facing version of
[battery-repair.md](../repairs/battery-repair.md) and
[battery-waterproofing.md](../repairs/battery-waterproofing.md). Those hold the full
evidence markers and the complete TODO list; this one is written for a stranger and
deliberately drops the apparatus. Keep the facts in sync — if a `[FILL]` gets answered here,
answer the matching TODO there too.
