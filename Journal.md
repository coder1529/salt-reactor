---
title: "Salt Reactor"
github: "https://github.com/coder1529/salt-reactor"
description: "making a arc reactor but salt"
created_at: "2026-12-25"
total_time: "5h"
---

# December 25, 2026: From solar to salt
<!-- fabricate:entry 7771 -->

Salt Reactor started as an arc reactor shaped power bank with solar, a hand crank and a water wheel. I wanted it to be automatic, so I dropped the crank. The water wheel only works in flowing water, so I looked at salt water cells, which work in still water. I decided to build a salt-only version first.

The plan is three magnesium and carbon cells in series, about 3V under load, going into a boost board for USB. These numbers are estimates, because I haven't tested a cell yet.

Today I finished the wiring diagram. Each cell needs its own salt water, because if the water connects, the cells short out. I also added a switch for the LED, so it doesn't use power all the time. The parts list is done too, at 76,105 won, and the GitHub repo is up.

Next, I'll model one cell tray in Fusion.

![](https://fabricate.hackclub-assets.com/4f99e47a5e1eb953b68581094b168629e255654e65927e0c789198f54be48713/image-png/wiring_diagram.drawio%20%281%29.png)

**Total time spent: 5h**
