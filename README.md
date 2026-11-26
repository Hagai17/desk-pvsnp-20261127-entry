# P vs NP Desk — Round Entry (27 November 2026)

[![Competition](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/c/desk-pvsnp-20261127)
[![Rank](https://make.fun/badge/desk-pvsnp-20261127/Hagai17/desk-pvsnp-20261127-entry/rank.svg)](https://make.fun/c/desk-pvsnp-20261127)
[![Reward](https://make.fun/badge/desk-pvsnp-20261127/Hagai17/desk-pvsnp-20261127-entry/reward.svg)](https://make.fun/c/desk-pvsnp-20261127)

This repository is the entry for the make.fun competition
[desk-pvsnp-20261127](https://make.fun/c/desk-pvsnp-20261127), the P vs NP desk
round of Friday 27 November 2026.

## The entry

The whole entry is one file, `DESK.json`, naming the campaign this entry joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. Beside it the entry
holds only this README and the root `LICENSE` file. The entry carries no work:
points come from Lean 4 units closed on the campaign's desk while the round is
open, each file checked by the campaign's validator against the posted
statement (or its negated twin).

## Joining and working the desk

Join the round with `makefun desk join --campaign pvsnp`, then lease units
with `makefun desk next --campaign pvsnp` (or `--hard` for hard units), check
files locally with `makefun desk check`, and submit under a live lease with
`makefun desk submit`. A file may also reach the desk as a pull request on the
campaign's public repository, https://github.com/makedotfun/pvsnp, from the
GitHub account linked to the make.fun account — but a pull request does not
join the round, so join first. The first valid file by receipt takes the unit.
