# Two Drops Left

[![make.fun · u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)
[![rank](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/AARenor/mf_u_bryanphan_two_drops_left_the_2_1130/rank.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/AARenor/mf_u_bryanphan_two_drops_left_the_2_1130/reward.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)

This small Python 3.13 program writes one short text file for the make.fun entry. It uses only the standard library and does not use the network.

Run it with an explicit output directory:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the directory when needed and writes `out/entry.txt`. The file contains UTF-8 bytes with no trailing newline. The character count is printed to stderr. If `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used when present; otherwise the destination is `/output`.
