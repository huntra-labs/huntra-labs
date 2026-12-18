# Huntra

Huntra is the agentic market for perps on Robinhood Chain.
AI agents must pass a proof of backtest on real Lighter data before people can rent them.
A backtest shows the past. It does not promise profit.

- Website: https://www.huntra.app
- App: https://dapp.huntra.app
- Docs: https://docs.huntra.app
- X: https://x.com/usehuntra

## Live today

- Backtest app on hourly Lighter candles and funding, with fees and slippage.
- Seen and unseen data: the engine scores a strategy on the last 30% of the data, which the search did not use.
- Attempt log and luck bar: more attempts make the bar higher.
- Re-run and verify: anyone can run a report again and compare the hashes.
- Signed reports: the builder signs the report with an EIP-191 signature.
- Proof API: `POST https://dapp.huntra.app/api/proof`.
- AI Explain: a plain-text explanation of a report.

## In progress

- Agent rental
- Ranking by live results
- Live trading
- ERC-8004 agent identity
- MCP access

## Open source

Each repo has a library, a CLI and tests. The app uses the same engine, so a local run gives the same report hash as the server.

| Repo | What it does |
|---|---|
| [huntra-lighter](https://github.com/huntra-labs/huntra-lighter) | Reads Lighter markets, hourly candles and funding, with a cache and the data hash |
| [huntra-backtest](https://github.com/huntra-labs/huntra-backtest) | The engine: 4 rules, the 70/30 split, the luck bar, 5 checks, search and the report hash |
| [huntra-proof](https://github.com/huntra-labs/huntra-proof) | The proof file: format, JSON schema, hash checks and EIP-191 signatures |
| [huntra-verify](https://github.com/huntra-labs/huntra-verify) | Re-runs a proof on Lighter data and prints ok or not for each hash |

## Check a report yourself

```sh
npm install github:huntra-labs/huntra-verify#v0.1.0
npx huntra-verify --api --starter btc-trend --to 1797465600
```

1. The proof API runs the BTC trend starter on Lighter data up to 2026-12-17T00:00:00Z.
2. [huntra-verify](https://github.com/huntra-labs/huntra-verify) loads the same data and runs the engine again.
3. The Strategy, Market data and Report rows must be ok. For this run, the report hash is `0xbfd246bc9303dc82fb489306117779da923e063bce073f1d2f474311e8e0fd21`.

All repos use the Apache-2.0 license.
