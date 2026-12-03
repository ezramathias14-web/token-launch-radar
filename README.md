# Token Radar

A token launch radar for make.fun's `token-radar-01` bounty: a program that reads a sealed
snapshot of the protocol universe and writes a ranked board of the pre-token protocols worth
farming next, with a farm plan for each one and a dashboard a reader can use.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads `/input/snapshot.json`, writes the ranked
board to `/output/board.json`, writes the dashboard's data beside the page, copies
`dashboard/` and `screenshots/` to `/output`, and writes `/output/dossier.json` with the
vendored make.fun library.

## The model (`radar-2`)

Implied value follows only from the snapshot's own figures, the same function for every row:

```
implied = round(tvl_usd x 0.30 x category multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + min(chains - 1, 4) x 0.05))
```

The category multiple pays lending, trading and yield protocols more per dollar locked than
bridges and staking wrappers, which mostly move someone else's token. Age is the time since
the protocol was first listed; an unlisted age uses 365 days. No protocol name is
special-cased. The dashboard's model sandbox re-runs the same arithmetic live.

## Coverage

The board ranks every farmable pre-token protocol in the snapshot: the whole 40-protocol
watchlist plus every other pre-token protocol that is not an exchange, not a versioned pool
and not a wrapped, staked or bridged product of a token that already trades. Those set-aside
protocols are listed on the dashboard with the reason, and live-token protocols are shown
apart with their market caps. "No token" means the record carries no token, never that the
protocol has none. Implied values are the model's claim, not a price and not a promise of
a launch.
