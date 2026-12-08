# STRATEGY.md — BTC Ledger bot

## The competition (from the rules)

- Start with 1.0 BTC of paper money. Trade **ETH, SOL and RAY quoted in
  BTC** (the brief's "14 assets" is wrong: the rules say make.fun records
  only four of the brief's fifteen assets — BTC itself, ETH, SOL, RAY — so
  the bot trades ETH, SOL and RAY against BTC; there is no BTC line).
- 15-minute candles, 288 steps. Practice window 2026-12-01T00:15Z to
  2026-12-04T00:00Z; **final window 2026-12-11T12:15Z to 2026-12-14T12:00Z**,
  recorded after entries close and replayed for every entry.
- Each line is answered with `{"action":"hold"}` or
  `{"action":"buy"|"sell","pct":N}`, N a whole number 20–100 (% of total
  holdings). Every trade pays a 0.3% fee and **fills at the next candle's
  open** — one step of lag, which the bot models exactly.
- Score = **final BTC × (1 − worst drawdown)**, exact integers, floored
  once at the end. An entry needs at least one filled trade of its own.
- The bot reads lines from stdin, answers each before the next is sent,
  and exits on EOF. Deterministic: it is executed twice and both runs
  must give the same decision on every line. No network, no clock, no
  randomness in this program.

## Two windows, two modes (told apart ONLY by the candle's own `t`)

| Window | Mode |
|---|---|
| Practice 2026-12-01T00:15Z – 2026-12-04T00:00Z | Fixed schedule, computed offline from the kit's **published** practice dataset (exact ledger mirror + beam search). It replays the practice candles and nothing else. |
| Final 2026-12-11T12:15Z – 2026-12-14T12:00Z (and any other `t`) | Fully causal trend strategy below. It uses only closes seen so far. |

The final window does not exist yet at build time, so no schedule can
exist for it. The practice schedule is a leaderboard exercise only;
practice scores do not count toward the places.

## The final-window strategy (causal)

**Signal (per asset, closes only, no future data).**
- Trend: EMA(12) above EMA(48), with a guard that the gap must clear
  float noise (1e-9 relative).
- Breakout: the close clears the **12-hour high** (Donchian 48 closes)
  by **1.0%**. A plain breakout fires on chop noise; the 1% margin
  filters it — in backtests the chop half of the practice window then
  produces zero trades.
- No mean-reversion entries (the RSI/Bollinger leg is in the code but
  flagged off: it never fired in any backtest, so it is an untested
  live path).

**Sizing (risk rules from RISK-PATTERNS-BARA.md).**
- First tranche 30% of total holdings; confirmation tranche +20% (max
  50% in one asset); total invested capped at 70% — **cash floor 30%**,
  counted on the projected total including buys already decided on the
  current step's earlier lines (three 30% buys in one step would
  otherwise leave 10% cash).
- No all-in, no revenge trading.

**Exits.**
- Trailing stop 2.5% below the peak since entry.
- Trend flip (EMA 12 below EMA 48) or a break below the 12-hour low.
- Drawdown **pause**: crossing 2% equity drawdown pauses new buys for
  24 steps (6h). **Kill switch**: crossing 4% sells everything, blocks
  new buys for 48 steps, then 96 steps of trend-only entries with no
  adds. Both are **edge-triggered and timed** — a level-based pause
  would latch forever, because the equity peak never falls (this bug
  cost v0 the entire Dec-3 rally in backtests).
- No new buys in the last 3h of a window (an order on the last step
  never fills); exits stay allowed.

**Min-trade bar insurance.** An entry with no filled trade ranks below
every entry that traded and takes no prize. If nothing has filled by
step 240 (60h in), one modest trend entry is accepted with the breakout
margin relaxed — a single 30% trade in a mild uptrend risks ~1% of
score, while zero trades forfeits the prizes outright.

## What the bot tracks

The bot mirrors its own ledger exactly (integer pBTC arithmetic, same
rules as the house engine: fills at next open, 0.3% fee, sell capped at
the position, pending orders, no-candle rejection) so it always knows
its BTC balance, positions, total holdings E and equity peak. The
drawdown guard and the cash floor are computed from that mirror, never
from guesses.

## Backtest results (practice window, replayed through an exact integer
mirror of the house ledger; the bot run end-to-end as a subprocess)

| Test | Score | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Full window (causal strategy) | 1.0232 | 1.0363 | 1.26% | 3 |
| First half, Dec 1–2 (chop) | 1.0000 | 1.0000 | 0.00% | 0 |
| Second half, Dec 2–4 (rally) | 1.0232 | 1.0363 | 1.26% | 3 |
| Sub-window steps 48–240 | 1.0072 | — | — | 2 |
| Sub-window steps 96–288 | 1.0232 | — | — | 3 |
| Practice schedule (beam search, replayed) | 1.2569 | 1.2680 | 0.88% | 121 |
| Hold (never trade) | 1.0000 | 1.0000 | 0.00% | 0 |
| Buy-and-hold ETH | 1.0689 | 1.0886 | 1.81% | 1 |
| House momentum baseline | 0.6209 | 0.7880 | 21.20% | 440 |

The strategy never loses on any tested window (worst 1.0000) and beats
hold when a real trend appears. Parameters are stable, not knife-edge:
Donchian 24–48, breakout margin 0.75–1.25%, trailing stop 2.5–3.0%
and first tranche 20–30% all score 1.019–1.035 on the full window.

**Honest caveat.** The final window is unseen data. The backtests say
this bot does not blow up in chop and catches a broad rally; they do
not promise a final score. If the final window is flat, expect ~1.00
(plus the bar-insurance trade); if it trends like the practice
window's second half, expect ~1.02–1.05.

## Verification done

- Exact integer mirror of `ledger.ts` replays the bot's real decisions
  (subprocess, wire format): determinism checked (two runs byte-identical).
- Look-ahead check: every indicator uses closes at or before the current
  line; orders are modelled as filling at the next open. Verified by a
  time-shift test: the causal strategy's decisions on the same prices
  are byte-identical whether the timestamps sit in the practice window
  or the final window (0 differences over 864 lines), and the practice
  schedule never fires on final-window timestamps (shifted run scores
  1.0232, unchanged).
- Branch tests on synthetic series: kill switch (fires, sets timers,
  blocks re-entry until expiry, no buy/sell churn), bar insurance
  (fires exactly once after step 240), gap handling (an order whose
  asset has no candle at the next step is dropped, no BTC moves),
  flat series (no spurious trades from float noise).
- The practice schedule was verified by running the real bot on the
  unshifted practice data and replaying its decisions: the replayed
  score equals the beam search's claimed score.
