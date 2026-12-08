# TRANSCRIPTS.md — AI coding-agent sessions that wrote this repository

Required by the bounty rules ("Every entry must carry the transcripts of
the AI coding-agent sessions that wrote its repository").

## Session 1 — research, design, build, verification (2026-12-08, WIB)

- **Agent:** a subagent of the user's personal agent (Muse), working as
  "LANE 2 — BTC Ledger" for the make.fun bounty
  `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`.
- **Task:** research the bounty (competition JSON, kit, RULES, house
  harness/engine), build a trading bot from scratch, verify it by
  backtest/replay, and leave the entry ready for the user to approve
  (no submit, no repo creation, no payment, no signing by the agent).
- **What was done, in order:**
  1. Fetched the competition JSON (5,904 submissions at the time;
     $50 pot, top-3 prizes $30/$14/$6; deadline 2026-12-11T12:00Z) and
     the kit; read the rules, `competition.yaml`, `protocol.schema.json`,
     the house harness source (`sim/btc-ledger/ledger.ts`,
     `engine.ts`) and the baselines (`hold`, `momentum`, `momentum-python`).
     Key finding: the title says "Trade 3 Assets" but the slug says
     "14" — the rules settle it: only ETH, SOL and RAY are recorded
     and traded against BTC.
  2. Read the risk-pattern file `RISK-PATTERNS-BARA.md` and the trading
     skills `backtest-lookahead-bias`, `backtesting-replay`,
     `drawdown-circuit-breaker`, `mean-reversion-trading`.
  3. Built an exact integer mirror of the house ledger in Python
     (`ledger_mirror.py`, kept out of the repo) and analysed the
     practice dataset (Dec 1–4: alts +7–10% vs BTC, flat chop then a
     sharp Dec-3 rally).
  4. Wrote `main.py` from scratch (the house baselines were read for
     the protocol only, not copied): causal EMA + Donchian-breakout
     trend strategy with a 1% breakout margin, tranche sizing, 30%
     cash floor, trailing stop, edge-triggered timed drawdown pause
     and kill switch, min-trade bar insurance, and a practice-window
     schedule computed offline by beam search over the published
     practice dataset.
  5. Verified: exact-mirror replay of the real bot run end-to-end
     (subprocess, wire format), determinism (two runs byte-identical),
     walk-forward halves and sub-windows, look-ahead discipline
     (time-shift test), and synthetic branch tests (kill switch, bar
     insurance, gap handling, flat series / float noise). Three real
     bugs were found and fixed during verification: a latching
     drawdown pause, a level-triggered kill switch that churned
     re-entries, and a cash-floor gate blind to pending buys.
  6. Results (practice window, causal strategy): score 1.0232, final
     BTC 1.0363, worst drawdown 1.26%, 3 trades; chop half 1.0000 with
     0 trades. Full numbers in `STRATEGY.md` and in the work log
     `RESEARCH.md` (kept outside the repo, in the bounty work
     directory).
- **No other agent session wrote code for this repository.** The
  repository was created and submitted by the user's parent agent /
  the user (the coding agent itself never creates the repo, never
  submits, never signs).
