## Hi there 👋

# Pavlo Borysovskyi

Automation developer: Python, TypeScript, browser automation, LLM pipelines and on-chain tools. Remote, Ukraine.
Telegram [@ai_serf](https://t.me/ai_serf)

## Projects

### OverHype — token launchpad on Elysium (Hyperliquid L2)
[overhype.wtf](https://overhype.wtf) · live on mainnet

Co-founded with a partner. I built the whole product myself: contracts, indexer, web app and server.

Every token launches on the same fixed terms. The creator sets only a name, ticker, image and an optional dev buy. There is no bonding curve and no taxes. The token goes straight into a Uniswap v4 HYPE/token pool, and its liquidity is locked for good.

- Solidity contracts on Foundry: launchpad, token and a Uniswap v4 hook. Tested with unit, fuzz, invariant and fork tests.
- Second version adds pairs priced in assets other than HYPE, plus an on-chain registry that binds X handles to wallets.
- My own indexer on Ponder and Postgres for prices, candles, holders and fees.
- Next.js web app with wallet connect, token pages, a bridge, and buyback & burn for the $OVERHYPE mascot token.
- Hosted on one Google Cloud VM with Docker Compose and Caddy. Media is stored locally and backed up to IPFS (Pinata).

`Solidity` `Foundry` `Uniswap v4` `Next.js` `wagmi/viem` `Ponder` `Postgres` `Docker` `GCP`

### Launch Radar — risk scoring for new Solana pools
[radar.dyor.guru](https://radar.dyor.guru) · live · built solo

A hackathon project: built for Colosseum and now entered in the CoinGecko hackathon. It watches new long-tail token launches on Solana and gives each one a 0–100 score for how coordinated it looks. The score is based on the first buyers' share, same-block buys, early dumping and repeat snipers. When there is little data, the score is scaled down. The table shows pool, age, liquidity, buyers and trades, the reasons behind each score, and the price change over 6 hours.

`Solana` `Helius API` `Solami` `CoinGecko API` `GCP`

### FleX — multi-account orchestration for X
Desktop app · preparing for release as a subscription product

One control panel for a team that runs many X accounts. Each account has its own isolated browser profile, persona and network settings, so the accounts never mix. The panel handles the routine work: it writes posts and replies with an LLM in each account's voice, schedules activity and manages proxies.

- Electron desktop app that drives browser profiles through Playwright.
- Works with Multilogin and other profile managers via API.
- LLM content generation tuned per persona.

`Electron` `Playwright` `Node.js` `LLM APIs`

---
Also: ClusterPulse (real-time Solana launch scoring, Python + ML), an n8n AI newsroom, and launch tooling for Solana and Robinhood Chain.
