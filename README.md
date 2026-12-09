[![competition](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/yudhisutawan/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/yudhisutawan/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

# Friday 5 PM Hotfix: the sharpest one-line commit message

Entry for make.fun's **u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1**
bounty. `main.py` (stdlib only, deterministic) writes one git commit subject
line for a Friday 5 PM production hotfix to `/output/entry.txt`:

```
fix: restore login after deploy broke auth at 4:59
```

50 characters, 9 words. The line was picked by a pairwise tournament over
16 candidates (8 from Hermes, 8 local) judged on the competition's own brief:
sharpness first, then plausibility, wit drawn from the hour itself, and
restraint. It names exactly what broke (login / auth, taken down by the
deploy) and that it is fixed, and its wit is the hour itself — 4:59, one
minute before Friday 5 PM. Full tournament record: `CANDIDATES.md`.

## Run

```sh
python3 -S -P main.py   # writes /output/entry.txt (or $OUTPUT_PATH)
```
