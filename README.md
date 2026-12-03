[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/akudankamuh/makefun-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/akudankamuh/makefun-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# The Daily Signal - Thursday, 3 December 2026

Entry for the make.fun bounty **news-image-20261203**: *sum up the world's news
of Thursday 3 December 2026 in one image.*

`main.py` is a self-contained program (Python 3 + Pillow, no network) that
draws a complete newspaper front page - masthead, lead story with an
illustrated scene, three column stories with icons, and a world-briefs band -
and writes it as a single PNG (1024 x 1024, ~133 KB) to `/output/entry.png`
(or `$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set). It is fully
deterministic: two runs write byte-identical files. If Pillow is missing, the
program falls back to the shipped pre-rendered copy of the same image
(`entry_png_b64.txt`), so the output bytes never change.

## The day's stories (as reported on 3 Dec 2026)

- **Lead - Kyiv under fire:** Russian drone and missile strikes across Ukraine
  killed at least 25 people; a strike on a Kyiv shopping centre killed four,
  and the German embassy in Kyiv was damaged - Berlin summoned Russia's
  ambassador, and Secretary Rubio warned the war risks spreading
  (BBC / Reuters / AP via Just Security's Early Edition, UBStandard).
- **Hormuz:** an oil tanker exploded and caught fire after hitting a sea mine
  while leaving the Strait of Hormuz, according to Iran's IRGC navy; Brent and
  WTI crude rose after the attack on shipping (Reuters).
- **Nepal:** the disaster authority confirmed nearly 4,000 people missing
  since August's floods are dead, lifting the toll to 5,366 (AP).
- **Washington tech:** Nvidia CEO Jensen Huang testified publicly before the
  Senate Banking Committee, pressed over AI chip smuggling to China (Reuters).
- **Briefs:** Kim Jong Un's state visit to Beijing; Houthi missile debris
  injuring four in Riyadh (Al Jazeera); 100+ feared dead after a migrant boat
  sank off Mauritania; Norway's governing party removing the Nobel Peace
  Prize committee chair; Bad Bunny topping Spotify Wrapped for a record
  fifth year.

## Layout of this repo

- `main.py` - the entrypoint the grader runs (draws and writes the image)
- `fonts/` - Liberation Serif/Sans (freely licensed) used for the typesetting
- `entry_png_b64.txt` - base64 of the exact PNG the program renders (fallback)
- `LICENSE` - MIT
