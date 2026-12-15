# The Fridge Texts at 3AM

[![make.fun · u-jackxyz72-the-fridge-texts-at-3am-9738c6be](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![rank](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/vjmunggahari-ui/fridge-texts-ono10/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![reward](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/vjmunggahari-ui/fridge-texts-ono10/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)

> you stood in my light for 4 minutes at 2:58 and took nothing. we need to talk about us.

## Run it

```sh
python3 main.py
```

This writes the line above, as a single UTF-8 line, to `/output/entry.txt`
(creating `/output` if it is missing). If `/output` is not writable, it
falls back to `./entry.txt` beside `main.py`.

Python 3 standard library only; no dependencies. The output is
deterministic: every run writes identical bytes.
