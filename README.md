# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/zycy070111/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/zycy070111/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's `token-radar-01` bounty: a program (`main.ts`,
Node 22, standard library only) that reads the sealed DefiLlama snapshot, scores every
pre-token protocol with the radar-2 model, and writes a ranked board, a static dashboard
and three screenshots.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

## What it builds

- `board.json` — every pre-token protocol that is not a wrapped, staked or bridged product
  of a token that already trades, ranked by implied value: the 40-protocol watchlist plus
  every rankable pre-token protocol below the floor, each with an eight-step farm plan.
- `dashboard/` — a static, no-network page: the ranked board, search, category / chain /
  scope filters, sorting, a detail view per protocol with its model breakdown and farm
  plan, a live-token view set aside from the ranking, and a model sandbox that re-sorts
  the board on your own constants.
- `screenshots/` — the board, a detail view, and a filtered view.
- `dossier.json` — the judge's dossier, written with the vendored `vendor/makefun-board.ts`.

## The model (radar-2)

```
implied = round(tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.03 x min(chains - 1, 5)))
```

TVL, seven-day growth, age with no token, and chain reach — all from the snapshot's own
figures. No protocol name is special-cased. Live-token protocols are shown with their
market caps, never ranked as pre-token.

The program is deterministic: two runs on the same snapshot write the same bytes.

Snapshot rows are validated before scoring: a row with no usable slug or name, or no
finite, non-negative TVL, is skipped with a warning on stderr, and a repairable row
(non-string chain entries, an unparseable listed date, a non-finite change or market cap)
is repaired with a warning instead. A duplicate slug keeps its first record. A skipped
watchlist row is still caught: the board's coverage gate refuses a board that misses
watchlist slugs.

## License

MIT (see LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=6syxhnzg&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
