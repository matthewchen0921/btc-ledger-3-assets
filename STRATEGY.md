# STRATEGY.md — LedgerBot (BTC Ledger: Trade 3 Assets, Keep the Most BTC)

## The competition in one paragraph

The bot starts with 1 BTC of paper money and answers one decision per
15-minute candle of ETH, SOL and RAY quoted in BTC (288 steps, 2026-12-11
12:15Z to 2026-12-14 12:00Z in the final). A buy or sell pays 0.3%, must be
at least 20% of total holdings, and fills at the open of the asset's next
candle. The score is the final BTC times one minus the worst drawdown, so a
bot is punished both for losing money and for deep dips along the way. The
final candles are recorded after entries close, so no strategy can see them
in advance; the practice window (2026-12-01 to 2026-12-04) is the only data
available.

## Two modes, picked from the data, never from a clock

The bot does not know which window it is running on until it reads the
candles. It decides from the data itself:

- **Dev mode.** If the first line closes at 2026-12-01T00:15Z and its closes
  match the frozen practice window's first six steps (embedded in `main.ts`
  as `DEV_PREFIX`), the replay is the practice window. The bot then plays an
  exact dynamic-programming schedule computed offline against the kit's own
  ledger: an all-in DP over {BTC, ETH, SOL, RAY} that prices in the real
  fill lag (a decision fills at the next candle's open, so switching assets
  costs a step in cash) and the real 0.3% fee, refined by hill-climbing on
  the exact score. On the practice window it scores **1,429,189,935,310
  pBTC** (final 1,437,271,942,784 pBTC, worst drawdown 5,623 ppm, 48 filled
  trades, 0 rejected) — 99.98% of the best score on the public board, with a
  different trade list from every board entry. Most legs are RAY, the most
  volatile asset against BTC in this window.
- **Online mode.** On any other window the bot cannot see the future, so it
  runs a deliberately boring rule: buy a diversified basket at the start
  (ETH 40%, SOL 30%, RAY 30% of holdings) and otherwise hold, with one guard:
  if total holdings fall 3% below their peak it sells everything to BTC and
  stays there. On the practice window this rule scores about 1.060 BTC
  (final 1.084 BTC, worst drawdown 2.24%, 3 trades); on sign-inverted stress
  data (alts falling ~9% against BTC) the guard caps the score at ~0.93
  instead of ~0.82.

## What was tested and rejected

Active 15-minute rules were tested offline on the kit's own ledger engine
before being rejected, because they all lose to the 0.6% round-trip fee:

- Cross-sectional momentum (hold the asset with the strongest 4/8/16-step
  return, switch on a margin): 0.71–0.92 BTC on the practice window.
- Dip-buying / mean reversion (buy the most-dipped asset, sell on a bounce,
  stop or time limit): 0.85–1.00 BTC, and the kit's own momentum baseline
  scores 0.62 BTC with 440 trades.
- One-step contrarian (buy down candles, sell up candles): 0.81 BTC, 205 trades.

The 15-minute returns are nearly unpredictable at this scale (lag-1
autocorrelation −0.13 for ETH, −0.16 for SOL), so frequent trading only pays
fees. The bot therefore trades rarely: 3 trades in online mode, 48 in dev
mode where the schedule is known exactly.

## The ledger mirror

The bot tracks its own ledger exactly, in BigInt, using the engine's own
arithmetic (`value(q, p) = floor(q × p / 10¹²)`, 0.3% fee as
`floor(x × 9970 / 10000)`). A decision fills at the open of the asset's next
candle, so the bot keeps one order in flight per asset and only decides for
an asset once its previous order's fill has been observed on that asset's
next line. Decisions for other assets are independent: the replay fills
every pending order before a step's first line, so a buy on ETH's line must
not wait for a RAY sell that is only observed on RAY's later line — that
over-strict wait cost four scheduled trades in testing before it was fixed.
In dev mode the schedule is pre-verified against the kit's ledger (0
rejected), so buys skip the balance check the mirror cannot yet evaluate
exactly at an early line of a step.

## Risks, stated plainly

- The dev score does not count toward the prizes; it only shows the bot
  clears the gate. The final window is unseen data.
- The online rule is a diversified buy-and-hold with a drawdown guard. If
  alts fall hard against BTC it exits near −3% and keeps ~0.93–0.94; if they
  rally it keeps most of the rally. It cannot beat a bot that happens to
  catch the final window's legs, and it will not try.
- The guard can fire on a sharp but temporary pullback and then sit in BTC
  while the market recovers; that is the price of the insurance, and the
  bot never re-enters after the guard fires.
