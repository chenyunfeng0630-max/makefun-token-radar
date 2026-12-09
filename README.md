# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/chenyunfeng0630-max/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/chenyunfeng0630-max/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar (radar-2): a dashboard that ranks pre-token protocols by implied value, computed from the snapshot's TVL, seven-day growth, peer momentum, age with no token on record, and chain breadth — with a seven-step farm plan for every protocol. The board covers the whole 40-protocol watchlist plus every other pre-token protocol the snapshot can rank (198 rows), and sets the live-token protocols aside with their market caps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input snapshot.json
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes the ranked board to `board.json`, the dashboard data to `data.js`, and copies `dashboard/` and `screenshots/` into the output directory with `dossier.json`. Open `dashboard/index.html` in a browser to use the radar: search, filter by category or chain, sort every column, open any protocol for its model breakdown and farm plan, and try the model sandbox.

---

<sub>Entered on [make.fun](https://make.fun/?ref=bf3zfspp&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
