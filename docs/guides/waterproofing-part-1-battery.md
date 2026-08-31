# Fully waterproofing the Exway Wave V1 — Part 1: the battery

## Intro

Hello, my name is Shahmir. I have been riding electric skateboards for over 6 years. I have a degree in Electrical and Computer engineering.

Waterproofing my electric skateboard is something that I think is absolutely necessary, and it is something I have a great deal of experience in. My previous electric skateboard was a Eovan Carbon Pro that I fully waterproofed and rode daily in heavy snow and slush.

The Exway Wave V1 is a significantly easier board to waterproof in my opinion. It already is designed with water resistance in mind. With the ESC fully potted, and the 180WH battery relatively sealed. I have several 99WH batteries, which ARE NOT water resistant or have any IPXX rating. (I found this out the hard way when it started raining during a ride)

![Riding in the wet — the morning that started all this](../../media/rides/wet-ride-01.jpg)

After inspecting the 99WH battery I realized that it has NO SEAL whatsoever and is fully exposed to any water that gets behind the battery.

---

## Initial Dissasembly and Observations

Taking apart the 99WH battery was very easy. Since there was no seal I just removed the 44 screws and was easily able to pull off the backplate of the battery with minimal light prying. Inside the main battery is held in place in 4 corners by screws with washers. The washers are what actually hold the battery in place and there is foam to ensure that there is is no hard rigid connection against the battery assembly, as well as minimize vibrations.

![Inside the opened pack — connector block, cells and the XT connector](../../media/waterproofing/silicone-05.jpg)

> **PHOTO NEEDED** — the backplate off with the pack still in the case, showing the four
> corner screws with washers and the foam. Nothing in the repo shows the retaining method,
> and it's the part of this paragraph a reader can't picture.

The connectors for the battery are held in place by very long screws. Both the power connector and battery communication connector and placed first, and then the USB connector is placed on top of them. The USB connector shares mounting screws with the other connectors on each side.

![The connector block seen from inside the case, with the cells behind it](../../media/waterproofing/silicone-03.jpg)

The BMS is directly integrated onto the battery pack. A few cell groups are connected with a wire, but the majority of them are connected right to the nickel tabs. Each connection is covered by silicone. If I had to replace the cells I would be careful not to trip any safeties and disconnect the BMS by removing the highest voltage cell group one at a time.

![The BMS sitting directly on the pack](../../media/bms/bms-on-pack-01.jpg)

On my inspection I could not find a permanent fuse on the BMS board. It is my guess that the BMS uses some kind of self resetting fuse along with a logic based shutdown. My reason for thinking it has a self-resetting fuse is due to previous comments made by Exway support to leave the battery alone for 24 hours when users were encountering issues with their batteries in other reddit threads.

---

## The corrosion, and where the factory coating stops

Since my battery was exposed to the elements, the BMS board had corrosion in several places. Much of the BMS board is conformal coated from the factory, however this coating did not cover the MOSFET bank on the BMS board or the button daughterboard. There were also places in the conformal coating where a proper seal was not created and corrosion was still able to happen. The corrosion was the classic green corrosion typical of water damaged electronics.

> **NOTE — no corrosion photo exists, and one can't be taken now.** The 24 August bench
> photos were checked: that macro is centred on `IC1` and the MOSFET bank isn't in frame, so
> it wasn't captured before cleaning. Two options, your call — say so in a half-sentence so a
> reader isn't left wondering, or grab a shot from the next 99 Wh pack you open if it happens
> to have any. Nothing else in the guide depends on it.

![The MOSFET bank — the lower half of the board, left uncoated from the factory](../../media/bms/bms-detail-ic1.jpg)

![The button daughterboard connector, the other uncoated area](../../media/bms/bms-on-pack-02.jpg)

Board had marking: `GW0N-1-V08`, date code `2025/09/26`. There were no search results anywhere online. The main IC was a 48-pin TQFP from what I could tell. The marking was not legible through the factory conformal coating. ;

---

## Fixing the water damage

To fix the water damage I used a clean toothbrush and 99% IPA. I would flood the BMS lightly with IPA and brush away any corrosions. Making sure that the IPA is applied in a way to wash away any pieces of corrosion and not just leave it on top of the BMS.

The MOSFETs were extremely sensitive to corrosion. Even after removing all the visible corrosion the battery was not responsive until I had cleaned around the MOSFETs many more times, making sure to get underneath the MOSFET the best that I could. Only after getting the gunk out from underneath the MOSFETs, did the board start working. The battery now would light up, and start charging. However it would get a fault when charging and bootloop the BMS. After cleaning some more and making sure the IPA was fully dried, the board began to have full normal functionality.

> **PHOTO NEEDED** — the MOSFET bank close up, ideally at the angle you were brushing from,
> to show what "underneath the MOSFETs" means. This is the single most transferable step in
> the whole guide and it currently has no picture.

---

## Recoating the board

Once the battery was fully functioning again, I used MG Chemicals 422C UV reactive silicone conformal coating to completely recoat the circuit board. Recoating all the factory conformal coat and making sure that the entire board was covered edge to edge, including any wire solder points. I applied 4-5 layers using a small paintbrush, ensuring that I had built up thick coverage of all components on the board. You can use a UV light or bring the workpiece near the sun to see what areas fluoresces blue.

![The recoated board in sunlight. The blue is the coating's UV indicator fluorescing — not the colour of the product, and not corrosion](../../media/waterproofing/bms-coated-03.jpg)

![Coverage around the connectors and the cell tap edge](../../media/waterproofing/bms-coated-05.jpg)

I applied two coats of the conformal coating to the button light daughterboard as well.

The conformal coating process is one that takes a lot of patience. You want to make sure that you build up several coats, making sure to let each of them dry for 30min-1hr in between. This is usually a great time to watch some youtube and do your coats while you watch your favourite sloptubers :)

After the coatings were all dry it came time to reassemble the battery and seal the casing.

---

## Sealing the casing

To seal the casing I used GE 100% Advanced Silicone 2 Window and Door caulking tubes. For these applications you want to pick a 99-100% silicone due to the elasticity and surface bonding that silicone provides. You want to make sure that you use a neutral cure, non acetoxy based silicone so that it does not create acetic acid as it cures. This can react with certain materials as well as cause corrosion on electronics.

I made sure to apply dielectric grease onto the JST connector for the button. As well as putting a dab of silicone to keep it from ever coming loose. Do not forget to reapply the black plastic circle onto the back of the daughterboard. I used another dab of silicone to keep it in place as the stickyness was gone after being removed. Silicone can also be applied around the edge of the button light diffuser. I forgot to do it in this battery, but I will be doing that for the rest of my batteries.

> **PHOTO NEEDED** — the button daughterboard with the grease on the JST and the black
> plastic circle back in place. Two separate small steps that are easy to skip and hard to
> describe without a picture.

When putting the connectors back into the casing I made sure to apply the silicone around the edges. I used a Q-Tip and tootpick to ensure I was able to control the amount applied. The toothpick was very useful for picking out any extra silicone that got into the connector itself.

![Silicone worked in around the connector block](../../media/waterproofing/silicone-01.jpg)

Do not screw in the connectors too hard, it will push them down and make them get pushed out of their sockets. Once the connectors were secured, I also used a Q-tip and toothpick to make sure the gaps were covered from the outside.

After this the only thing left was to apply silicone around the battery case itself. I made sure to wipe down the contact surfaces to ensure as clean of a mating surface as possible. This is where the bulk of the water ingress is stopped so its important to ensure that the seal is reliable. After applying the silicone and closing the case, wipe off all the silicone that squeezes out. And then screw in the case screws for the battery. I then used a Q-tip to get the excess silicone out of all the little nooks and crannies around the battery case.

> **PHOTO NEEDED** — the silicone bead laid around the case mating surface before closing
> it, and ideally the squeeze-out after. This is the seal that does most of the work.

---

## Waterproofing the button

The last step is to use Gorilla Waterproof Patch and Seal clear tape and some clear packing tape to create a water proof seal around the button of the battery.

![Gorilla Waterproof Patch & Seal](../../media/waterproofing/silicone-65.jpg)

Cut a small square or circle in the clear packing tape, and place it on the button. The sticky side of the tape should be facing away from the button. It SHOULD NOT be sticking to the button. Then you should cut a larger piece out of the Gorilla Waterproof Patch and Seal tape, this tape will be the main defense against water getting into the button. The packing tape piece helps ensure a bubble of air around the button so that the waterproof tape does not leave it permanently pressed down.

> **PHOTO NEEDED** — the finished button: packing tape square down first, then the Gorilla
> patch over it. This trick is the most original thing in the guide and right now the only
> image is the tape roll.

Congrats! You have now fully waterproofed your Exway Wave V1 battery! These techniques can also be applied to other electric skateboards and devices. I have not personally tested if the Exway Wave V2 batteries are built the same, but I imagine that the process will be extremely similar.

---

## Materials

| Item | Spec |
| --- | --- |
| MG Chemicals 422C conformal coating | 55 mL bottle, UV indicator |
| GE Advanced Silicone 2, Window & Door | 100% silicone, neutral cure, clear, 298 mL |
| Gorilla Waterproof Patch & Seal tape | clear |
| Clear packing tape | — |
| Dielectric grease | Permatex, 85 g, part 22064 |
| 99% isopropyl alcohol | 473 mL |
| Small paint brush | ~6 mm |
| Toothbrush | clean |
| Q-tips and toothpicks | — |
| Screwdrivers | — |

![Everything laid out](../../media/materials/materials-01.jpg)
