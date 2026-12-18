[![make.fun · u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3](https://make.fun/badge/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3.svg)](https://make.fun/bounty/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3) [![rank](https://make.fun/badge/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3/syarifuddin14okt-svg/make-fun-alarm-cat-01/rank.svg)](https://make.fun/bounty/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3/leaderboard) [![reward](https://make.fun/badge/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3/syarifuddin14okt-svg/make-fun-alarm-cat-01/reward.svg)](https://make.fun/bounty/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3)

# World's Worst Alarm Clock: Wake the Cat

A caption-free 1024x1024 PNG drawn entirely in code (Node standard
library only, deterministic, no network): a small red twin-bell alarm
clock throws everything it has at a huge orange cat — shouting through a
megaphone, banging its own bell with a spoon, sweating, shaking, one leg
kicking — while the cat sleeps blissfully on, paw draped over its ear,
sleep bubbles rising. A tipped coffee cup and an ignored fish skeleton
say the rest. No text anywhere in the picture; the committed `entry.png`
is the exact render the program produces.

## Run

```sh
node main.ts
```

Writes `/output/entry.png` by default; set `MAKEFUN_OUTPUT_DIR` to write
elsewhere, e.g. `MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts`. The program
verifies the gate on read-back: whole PNG, 1024x1024, at most 1 MiB.
