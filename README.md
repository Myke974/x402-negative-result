# Flash-loan arbitrage at retail scale on Arbitrum: a measured negative result

I'm Mickaël, a quantitative trader on Réunion Island. This is the most useful thing I have to put out first: a measurement that closes a strategy before anyone spends six weeks building it.

## The claim

Every crypto channel repeats the same playbook: flash loans make arbitrage capital-free — borrow millions, capture the spread between two DEXes, repay in the same transaction, keep the difference, risk-free.

A flash loan supplies **capital**, not **spread**. The variable that decides is this one:

```
taker_edge_bps = dislocation_bps - fee_floor_bps
```

- `dislocation_bps` — how far apart the two venues' executable prices are
- `fee_floor_bps` — the two swap fees you must pay to cross

On 2026-11-27, from 08:58:32 to 16:50:23 UTC — 7 h 52 min, 1,700 completed cycles, 45,985 recorded observations, zero warnings — a 15-second poller quoted every same-pair two-hop route on Arbitrum One: 13 tokens, 7 DEX venues, 288 pools, 39 pairs trading on at least two venues.

**`taker_edge_bps` never went positive. Not once in 45,985 observations.**

The best real dislocation was **+17.10 bps** (USDT/USDC.e, Sushi V2 → Camelot V2) against a **60.0 bps** stacked fee floor: **−59.02 bps net**. On a $1 flash loan you lose 0.59%. On a $1,000,000 flash loan you lose $5,902.

## Five claims, each measured

1. **"Flash loans make arbitrage capital-free, therefore risk-free."** Capital is not the binding constraint. With a negative gross edge, size is a loss multiplier. "Capital-free" removes the funding problem and leaves the edge problem untouched.

2. **"Find the biggest spread."** Dislocation and fee floor are positively correlated here: the widest quotes sit on the pools that charge the most to trade them — which is why nobody has closed them. Ranking opportunities by spread ranks them by unprofitability.

3. **"Start with stable pairs, it's safer."** The stable pair was the most efficient thing measured — Camelot V3 (~1 bp) versus Camelot V2 (30 bp) on USDC.e/USDC quoted −0.09 bps. Two venues agreeing within a basis point means better-capitalised actors already competed it to zero. Safety and emptiness are the same property here.

4. **"You just need to be faster."** Ordering decides who captures a spread that exists, never whether one exists. Arbitrum's Timeboost express lane has been decommissioned; per-transaction priority-fee auctions on 250 ms blocks are live (97% of priority fees to the DAO treasury). No bid makes a −59 bps transaction profitable.

5. **"The mid-price says there is an opportunity."** Every "actionable" row the taker version logged — 65 of them — was an artifact: all in three cycles, each 30-31 s after a failed block fetch left fresh V2 reserves beside a stale V3 `slot0`. Re-measuring the same nine pools live gave 9.4-14.0 bps on WETH, not the 150-240 bps the log claimed. The poller is now fail-closed: signals are suppressed, observations are tagged `stale_state`, and every row carries the block it was measured at.

The maker variant (1,700 cycles, same data) also shows one Uniswap V3 USDC/USDC.e pool with a persistent **+8.41 bps net maker edge on 1,681 of 1,700 cycles** — exactly on the 30 bps fee tier. That is LP rent, not spread capture.

## What this does not prove

- **One chain.** Arbitrum One only — not Base, Optimism, Polygon or Solana.
- **One universe.** 13 tokens, stable and blue-chip pairs. Long-tail pairs on 100 bps tier pools were not tested and could behave differently.
- **One instrument cadence.** A 15 s poller observes about 1 block in 60 at 250 ms blocks. The null result says: no dislocation persisted longer than 15 seconds. Sub-block dislocations are invisible to it — the regime priority-fee searchers operate in.
- **One strategy family.** Nothing here tests CEX↔DEX, perp funding, liquidation capture or bridging.
- **One window.** 7 h 52 min. The frequency of episodic dislocation is not established.

So not "we were too slow" — rather: the thing we can see is empty, and the thing that is not empty is not visible to us. Both halves close the strategy.

## Check it yourself

These two SHA-256 manifests are free. They pin the row counts and the hashes of the raw ledger (46,846 rows, 338,455 bytes) and of the 36-file instrument:

- https://api.arem974.org/ledger/flashloan-observations/manifest
- https://api.arem974.org/instrument/flashloan/manifest

Both are copied verbatim in this repository: [`data/ledger-manifest.json`](data/ledger-manifest.json) and [`data/instrument-manifest.json`](data/instrument-manifest.json).

The full report — measured tables, reproduction commands, the full "what this does not prove" section and the citation block — is here: **https://api.arem974.org/report/flashloan-negative-result**. 5 USDC, payable in USDC on Base over x402, no account, no API key. Raw ledgers: 25 USDC. Read-only instrument: 10 USDC. The gateway catalogue is free at https://api.arem974.org/llms.txt.

Why charge for it? Measuring cost a week of engineering and one falsified run. The report is cheaper than the tokens you would burn re-deriving what is already on the forums. And the free manifest gives anyone the means to check that I am not making it up.

## If you are about to build

Compute `net_bps = dislocation_bps - stacked_fee_bps` for your route first. If `net_bps <= 0`, no amount of capital, speed, routing or cleverness changes it. The report supplies the fee-floor concept, the `headroom_bps <= 0` test that closes a pair permanently, the stale-snapshot signature, and the ordering-regime correction.

---

**Mickaël D. PIERRE · A.R.E.M.974 · Réunion Island**
[myke974.arem974.org](https://myke974.arem974.org) · [All links](https://myke974.github.io/Journal/index.html)
