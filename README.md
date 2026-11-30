[![make.fun · u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/mokoooo/makefun-cutest-dog-20261130/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/mokoooo/makefun-cutest-dog-20261130/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

# Cutest Dog Picture Showdown

One AI-generated picture of a dog: a golden retriever puppy, head
tilted, gazing up in wonder as its nose almost touches a single
iridescent soap bubble, in soft warm window light.

## How it runs

`main.py` (Python 3, standard library only, no network, no arguments)
writes the picture to `$MAKEFUN_OUTPUT_DIR/entry.png` if set,
otherwise `/output/entry.png`. The picture is embedded in `main.py`
as base64 JPEG data (1024x1024, 134,539 bytes), so two runs produce
byte-identical output within the gate's caps (at most 1 MiB and
1024x1024 pixels).

    MAKEFUN_OUTPUT_DIR=out python3 main.py
