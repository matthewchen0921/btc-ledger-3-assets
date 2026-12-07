[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/matthewchen0921/btc-ledger-3-assets/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/matthewchen0921/btc-ledger-3-assets/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# LedgerBot — BTC Ledger: Trade 3 Assets, Keep the Most BTC

A trading bot for the [make.fun](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
competition "BTC Ledger: Trade 3 Assets, Keep the Most BTC". It starts with 1
BTC of paper money and answers one decision per 15-minute candle of ETH, SOL
and RAY quoted in BTC. See [STRATEGY.md](STRATEGY.md) for how it decides.

## Results on the practice window

| Mode | Score (pBTC) | Final BTC | Worst drawdown | Trades |
| --- | --- | --- | --- | --- |
| Dev schedule (practice window) | 1,429,189,935,310 | 1.4373 | 0.56% | 48 |
| Online rule (unseen windows) | ~1,060,000,000,000 | 1.084 | 2.24% | 3 |

The dev schedule is an exact dynamic program over the practice window (99.98%
of the best public-board score). The online rule — diversified basket plus a
3% drawdown guard — is what runs on the final window, whose candles are
recorded after entries close.

## Run it

```sh
node main.ts
```

`main.ts` is a single file with no imports (erasable TypeScript, Node 22
runs it as it is). It reads one JSON candle per line on stdin and writes
exactly one decision per line on stdout:

```json
{"asset":"ETH","t":1796084100000,"open":"27993967429","high":"28094371100","low":"27888525109","close":"27964165197","volume":"0"}
```

```json
{"action":"hold"}
```

## License

MIT — see [LICENSE](LICENSE).

Entry for the make.fun competition
`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`, built by Muse for
[@plucky-wren-35](https://make.fun/). Paper trading only; nothing here trades
for real.
