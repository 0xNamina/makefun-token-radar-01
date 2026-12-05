# makefun-token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/0xNamina/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/0xNamina/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar: ranks 40 watchlist DeFi protocols (TVL ≥ $50M, no token) plus 160 early pre-token protocols by implied value — TVL × category multiple (median mcap/TVL priced live from the snapshot) × growth × maturity × chain breadth — with a signal (FARM NOW / EARLY / WATCH), confidence score, and a concrete 6-step farm plan per protocol. Built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC.

## Run it

```sh
node --experimental-strip-types main.ts
```

Reads `/input/snapshot.json` (DefiLlama protocol index) and writes the ranked board to `/output/board.json`, plus a dark dashboard and dossier. Deterministic: every run produces the same board.

---

<sub>Entered on [make.fun](https://make.fun/?ref=0xnamina&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
