[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Adnanhasim8/makefun-png-squeeze-20261129/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Adnanhasim8/makefun-png-squeeze-20261129/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# png-squeeze — smallest lossless PNG for 1280×720 screenshots

One program (`main.ts`, Node 22, built-ins only) re-encodes every screenshot
of a set losslessly, in as few bytes as it can. It decodes each input PNG to
RGBA, then searches for the smallest exact representation:

- **Colour-type reduction** — palette (≤256 colours, tried in count,
  luminance and first-appearance order), grey, grey+alpha, RGB/RGBA, and
  RGB/grey + tRNS key when a single transparent value lets the alpha channel
  go. Fully transparent pixels keep their exact RGB.
- **Per-row filter search** — fixed None/Sub/Up/Paeth, minimum-sum,
  fewest-distinct-pairs, and brute force (each row's five filters weighed by
  a real level-4 deflate after the previous 32 KiB), screened at zlib level 6.
- **Final encode** — the winning filtered stream is re-encoded at zlib
  level 9 (default and filtered strategies, memLevel 9/8) and as block-split
  streams (streaming deflate with `Z_SYNC_FLUSH` boundaries at 128/256/512 KiB,
  which give each block a fresh Huffman table while matches still span blocks);
  the smallest stream wins.
- **Gate** — every written answer is decoded again in-process and asserted
  pixel-identical to the input (all four channels) and ≤ 4 MiB; anything that
  fails falls back to an exact stored copy. Fixed work only, no clock reads,
  so two runs write byte-identical outputs.

## How to run

```sh
# On the practice set from the kit:
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
# In the grader: node /bot/main.ts reads /input/<id>/image.png and writes
# /output/<id>/image.png for all 8 instances, in one run.
```

## Measured practice score

Practice set (8 instances, 1280×720 RGBA), scored with the kit's
floor/target scale (`points = 1000 × (floor − bytes) / (floor − target)`):

| instance | theme | bytes | scale bytes | points |
|----------|-------|------:|------------:|-------:|
| i001 | flat  | 12,326 | 13,547 | 726.7 |
| i002 | rich  | 51,311 | 55,063 | 712.1 |
| i003 | alpha | 105,211 | 107,892 | 683.2 |
| i004 | grey  | 105,519 | 110,521 | 696.8 |
| i005 | flat  | 16,355 | 18,669 | 749.3 |
| i006 | rich  | 176,923 | 185,295 | 696.8 |
| i007 | alpha | 60,546 | 64,285 | 705.4 |
| i008 | grey  | 24,476 | 26,807 | 724.6 |
| **total** |  | **552,667** | 584,079 | **711,879 / 1,000,000** |

All 8 outputs verified pixel-identical to their inputs (independent decode
and per-pixel compare). For comparison, the house baseline (fixed-Paeth RGBA,
zlib level 9, no colour reduction) measures **416,453** on the same practice
set. Two consecutive runs produce byte-identical outputs.
