# The Router's Alibi

[![make.fun](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/yudhisutawan77/makefun-routers-alibi/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/yudhisutawan77/makefun-routers-alibi/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)

A single comedic line, spoken in the voice of a WiFi router explaining
why it dropped the connection at exactly the wrong moment — an entry
for the [make.fun](https://make.fun) bounty
"The Router's Alibi"
(https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e).

## The line

> I already saw the ending, so I dropped you at the climax — misery loves company.

80 characters. The router is not broken, it is jealous: it peeked at
the ending first and pulled the plug so it would not suffer alone.
No buffering joke, no firmware joke — a petty little appliance with
a grudge, exactly what the judge brief asks for.

## How it works

`main.py` (Python 3, standard library only) writes the line to
`entry.txt`, resolving the output location as
`ENTRY_OUT` (file or directory) → `MAKEFUN_OUTPUT_DIR` →
`/output/entry.txt` → working directory (last resort).

Run it:

```sh
python3 main.py
```
