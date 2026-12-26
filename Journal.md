---
title: "Salt Reactor"
github: "https://github.com/coder1529/salt-reactor"
description: "making a arc reactor but salt"
created_at: "2026-12-25"
total_time: "17h 30m"
---

# December 25, 2026: From solar to salt
<!-- fabricate:entry 7771 -->

Salt Reactor started as an arc reactor shaped power bank with solar, a hand crank and a water wheel. I wanted it to be automatic, so I dropped the crank. The water wheel only works in flowing water, so I looked at salt water cells, which work in still water. I decided to build a salt-only version first.

The plan is three magnesium and carbon cells in series, about 3V under load, going into a boost board for USB. These numbers are estimates, because I haven't tested a cell yet.

Today I finished the wiring diagram. Each cell needs its own salt water, because if the water connects, the cells short out. I also added a switch for the LED, so it doesn't use power all the time. The parts list is done too, at 76,105 won, and the GitHub repo is up.

Next, I'll model one cell tray in Fusion.

![](https://fabricate.hackclub-assets.com/4f99e47a5e1eb953b68581094b168629e255654e65927e0c789198f54be48713/image-png/wiring_diagram.drawio%20%281%29.png)

**Total time spent: 5h**

# December 26, 2026: The end of Salt Reactor, In Chronicle Order
<!-- fabricate:entry 7867 -->

> ## 12:00am-2:30am: Planning and CAD

I set up the Fabricate project, the GitHub repo and the BOM. Then I drew the wiring diagram and went back to add a switch for the LED.

After that I moved to Fusion and modeled the tray, the four layers, a stack of three, and the base. A lot went wrong:

- The revolve came out looking like a mushroom
- One sketch was on the wrong plane
- The trays overlapped because my spacing was off
- The USB hole cut into the floor

## Afternoon: Case

I designed the outer case with the front, text and LED. Then I realized the trays were sealed inside with no way to get them out, so I split off a lid and a back plate. I also added vents at the front so hydrogen can't get trapped.

To hold the trays, I added rails and posts. The rails touched the trays at first, so I moved them out.

## Evening: PCB

I drew the schematic and laid out the board in EasyEDA. I made two mistakes here:

- The switch was shorted, so the LED was always on
- The traces were 10 mil instead of 1 mm

I fixed both and finished with 0 DRC errors.

![](https://fabricate.hackclub-assets.com/623a12afa9147093dfe710e1b4bd177b179be0eed3e7ebaf88ebb28583953501/image-png/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-12-26%20174005.png)

**Total time spent: 12h 30m**
