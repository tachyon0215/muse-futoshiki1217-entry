# Futoshiki Blitz entry

A fast Futoshiki solver in a single `main.py` (Python standard library
only). It reads the batch from the input directory
(`MAKEFUN_INPUT_DIR`, default `/input`) and writes the solved grids to
the output directory (`MAKEFUN_OUTPUT_DIR`, default `/output`).

Method: bitmask domains per cell; queue-driven propagation (a fixed
cell removes its value from its row and column; each inequality trims
the smaller cell below the larger cell's maximum and the larger cell
above the smaller cell's minimum, so bounds travel through empty
cells along inequality chains); hidden singles in rows and columns,
rescanning only rows/columns whose cells changed; branching on the
cell with the fewest remaining values (ties broken by inequality
degree), trying larger values first.

Measured locally: the public practice file (31 puzzles) runs in about
43 ms including interpreter start, and on 126 self-generated minimal
puzzles (mostly 8x8, generated like the hidden tests: random Latin
square, inequalities read off it, clues removed while the solution
stays unique) the solver totals about 0.13 s in-process, versus about
12.8 s for a sweep-propagation reference-style solver on the same
puzzles.

[![make.fun · u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
[![rank](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/tachyon0215/muse-futoshiki1217-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
[![reward](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/tachyon0215/muse-futoshiki1217-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
