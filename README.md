# DreamDEX Bot Kit — Starter Tutorial

A containerized, on-chain CLOB (Central Limit Order Book) trading bot pipeline deployed via GitHub and Railway using the [DreamDEX SDK](https://docs.dreamdex.io) on the Somnia blockchain.

This repo is the entry point. The full working fork with all strategies, scripts, and packages is here:
👉 **[rcortez056-spec/dreamdex-bot-kit-main](https://github.com/rcortez056-spec/dreamdex-bot-kit-main)**

---

## What This Does

Automates repetitive dry-run tracking and order execution in the background — no manual babysitting of routine market loops.

- **Network:** Somnia testnet
- **Strategy:** Starter spread bot on `SOMI:USDso`
- **Execution:** Runs 24/7 via Railway (containerized)
- **Mode:** Dry-run by default — no real funds at risk during testing

---

## Quick Start

### 1. Fork the main repo

```bash
git clone https://github.com/rcortez056-spec/dreamdex-bot-kit-main
cd dreamdex-bot-kit-main
npm install
```

### 2. Configure your environment

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```env
NETWORK=testnet
DRY_RUN=true
STRATEGY=starter
PRIVATE_KEY=0xYOUR_FUNDED_WALLET_KEY

SYMBOL=SOMI:USDso
STARTER_SPREAD_BPS=10
STARTER_SIZE_USDso=20
STARTER_TICK_MS=5000
```

> ⚠️ **Never commit your `.env` file.** It is gitignored by default. Keep your private key out of version control.

### 3. Run dry-run on testnet

```bash
npm run start
```

The bot will begin executing the starter spread strategy in dry-run mode — logging orders without submitting them on-chain.

### 4. Deploy to Railway

Connect your GitHub fork to a Railway service, set your environment variables in the Railway dashboard (never in the repo), and deploy.

---

## Strategy: Starter Spread

The starter strategy places symmetric bid/ask orders around the mid-price at a fixed spread (`STARTER_SPREAD_BPS`). It re-evaluates every tick (`STARTER_TICK_MS` ms) and resets position sizing based on `STARTER_SIZE_USDso`.

**Good for:** Learning the DreamDEX order flow, testnet stress testing, and baseline market-making logic before moving to advanced strategies.

---

## Full Walkthrough

For the complete build breakdown — from forking to cloud execution:

📄 **[The "Slow and Steady" Approach — DEV.to](https://dev.to/rcortez056/the-slow-and-steady-approach-20bp)**

---

## Resources

- [DreamDEX Protocol Docs](https://docs.dreamdex.io)
- [Somnia Blockchain](https://somnia.network)
- [Full Strategy Repo](https://github.com/rcortez056-spec/dreamdex-bot-kit-main)
- [LinkedIn](https://linkedin.com/in/ramon-cortez-a227a2112)

---

*Built by Ramon Cortez — AI Systems Architect, San Diego*
