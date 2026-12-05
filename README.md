![make.fun competition](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8.svg)
![make.fun rank](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/Fawulana/u-anii-rapid-btc-call-sprint-5befcdb8-entry/rank.svg)
![make.fun reward](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/Fawulana/u-anii-rapid-btc-call-sprint-5befcdb8-entry/reward.svg)

# Rapid BTC Call Sprint — make.fun entry

One committed line on where Bitcoin goes next, after the crash below $46,000.

- `main.ts` — the entry program (Node 22, stdlib only): writes the single call to `/output/entry.txt`. Deterministic and offline — a fixed line, no network, no randomness, no clock reads.
- Entry: [Rapid BTC Call Sprint](https://make.fun/c/u-anii-rapid-btc-call-sprint-5befcdb8)

## The call

> Bitcoin bounces from $41,700 to $48,000 within 48 hours — the crash flushed the leverage, leaving a clean floor for buyers.

Grounded 2026-12-05 ~08:17 WIB: BTC ~$44,500 (CoinGecko $44,502, BingX $44,560), down ~16% in 24h, 24h low $41,739, 24h high $53,298. The $41,700 level is the flush low; $48,000 is a ~8% rebound from here.

## Run

```sh
node main.ts
cat /output/entry.txt
```
