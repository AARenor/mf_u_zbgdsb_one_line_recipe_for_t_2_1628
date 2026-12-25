# One-line ramen recipe

This is a small Python 3.13 entry that uses only the standard library and writes one short text file.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory when necessary and writes `out/entry.txt`. It prints the character count to stderr. The file is UTF-8 and ends immediately after the final character: there is no trailing newline.

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used instead. If neither variable is set, the program writes to `/output`.

[![make.fun · u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636)
[![rank](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/AARenor/mf_u_zbgdsb_one_line_recipe_for_t_2_1628/rank.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/AARenor/mf_u_zbgdsb_one_line_recipe_for_t_2_1628/reward.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636)
