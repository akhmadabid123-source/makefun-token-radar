# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/akhmadabid123-source/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/akhmadabid123-source/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar "radar-2": a pre-token protocol board ranked by implied value, built for make.fun's "Build the best token launch radar" bounty. It reads a sealed DefiLlama snapshot, covers the whole 40-protocol watchlist, adds 160 early pre-token protocols below the floor chosen by implied value, and shows a farm plan for every row.

## How the value is computed

The peer multiple is calibrated from the snapshot itself: the median market-cap-to-TVL ratio of live-token protocols in the same category (global median 0.205 on this snapshot), clamped to 0.05–0.80. Then a sublinear size curve, clamped 7-day growth, maturity from how long the protocol has run with no token on record, and a small per-chain breadth bonus:

```
implied = round(peer(category) x tvl_usd x size(tvl) x growth x maturity x breadth)
```

"No token" always means the record carries no token, never that the protocol has none. Implied value is a model, not a promise, and it does not predict whether or when a token is issued.

## Top 10 by implied value (snapshot 2026-11-14)

| Rank | Protocol | Category | TVL | Implied value |
| --- | --- | --- | --- | --- |
| 1 | Steakhouse Financial | Risk Curators | $2.75B | $411.1M |
| 2 | Gauntlet | Risk Curators | $1.58B | $258.0M |
| 3 | Veda | Onchain Capital Allocator | $1.56B | $243.3M |
| 4 | USDD | CDP | $1.06B | $129.9M |
| 5 | Upshift | Onchain Capital Allocator | $499.1M | $96.8M |
| 6 | Bittensor dTAO | Dexs | $376.0M | $74.3M |
| 7 | OnRe | RWA | $308.9M | $62.5M |
| 8 | Nonce Capital | Risk Curators | $513.8M | $62.1M |
| 9 | OpenTrade | RWA | $241.5M | $56.9M |
| 10 | Plume Vaults | RWA | $211.5M | $53.5M |

The full board has 178 rows (40 watchlist + 138 early) in `board.json`, each with a 7-step farm plan.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/input/snapshot.json
```

Node 22.18 or later, standard library only, no network. `main.ts` writes `board.json`, `data.js`, `dashboard/` and `screenshots/` into the output directory, plus `dossier.json` built with the vendored `vendor/makefun-board.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=al-ghifari&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
