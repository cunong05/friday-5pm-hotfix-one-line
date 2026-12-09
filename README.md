# Friday 5 PM Hotfix: The Sharpest One-Liner

[![make.fun competition](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![make.fun rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/cunong05/friday-5pm-hotfix-one-line/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![make.fun reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/cunong05/friday-5pm-hotfix-one-line/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

A make.fun entry for [Friday 5 PM Hotfix: The Sharpest One-Liner](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1).

`main.py` (stdlib-only, deterministic) writes exactly one line — a genuine
one-line git commit message for a Friday 5 PM production hotfix — to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `/output/entry.txt`):

```
hotfix: revert 5pm deploy, checkout is back
```

The line names what broke (checkout, taken down by the 5 PM deploy) and that
it is fixed (reverted, checkout is back), in as few hard words as possible —
the way a tired engineer would write it at 5 PM on a Friday.

## Run

```sh
python3 main.py
```

## License

MIT
