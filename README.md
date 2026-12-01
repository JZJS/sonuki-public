<p align="center">
  <img src="public/sonuki.png" alt="Sonuki, a tanuki with an orange scarf" width="150">
</p>

<h1 align="center">Sonuki</h1>

<p align="center"><strong>Swap, automate and grow on SoDEX, at your own pace.</strong></p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#whats-inside">What’s inside</a> ·
  <a href="#data-and-safety">Data &amp; safety</a> ·
  <a href="#sodex-references">SoDEX references</a>
</p>

Sonuki is an independent Builder application on [SoDEX](https://sodex.com). It brings token conversion, automated trading strategies and long-term investing into one calm, forest-themed interface, with a guide for first-time users and a companion who explains what is happening in plain words.

Sonuki’s **S** scarf means **Smart. Safe. Simple.** Built on SoDEX.

> Sonuki is not an exchange, a broker or a blockchain. Orders are placed on SoDEX and signed by your own wallet. Trading can lose capital, leverage can cause rapid losses, and animated illustrations are not forecasts.

---

## What’s inside

| Area | What you can do |
| --- | --- |
| **Home** | A five-scene introduction to Sonuki with live SoDEX market context. |
| **Guide** | Answer three questions and get one matched product, a walkthrough and a ready draft. |
| **Swap** | Convert between SoDEX Spot and Wealth tokens with the route and fees shown first. |
| **Bots** | Run Flash or Grid strategies, and explore Hedge while it is in development. |
| **Wealth** | Buy curated or custom baskets, set up recurring plans and track allocations. |
| **Explore** | Preview upcoming tools and pin up to two extra tabs. |
| **Blind Boxes** | Earn boxes from trading volume, then open, merge, send or trade them. |
| **Sonuki companion** | A small mascot that turns app messages into short, friendly lines. |

### Home

Five full-screen scenes, one per scroll on desktop and natural scrolling on mobile:

1. **Trailhead.** A still forest scene with wooden signposts to Swap, Bots and Wealth. Hover the S on Sonuki’s scarf to see what it stands for.
2. **Ecosystem.** Swap, Bots and Wealth side by side, with live SoDEX counts for Spot, Perps and Wealth markets and the current BTC price.
3. **Bots and leaderboard.** Animated Flash, Grid and Hedge mechanics, live BTC and ETH prices, and a top-three board for verified, opt-in traders.
4. **Wealth.** Smart Recurring and Smart Wealth Pool, with an interactive allocation ring for each preset pool and the real seven-day price change of its assets.
5. **Explore.** Upcoming tools and a direct way into the Guide.

Sonuki-attributed totals (users, volume, trades, leaderboards) appear only when a verified, reconciled ledger is connected. Without one, the page shows a compact empty state instead of placeholder numbers.

### Guide

A short onboarding flow in four stages: **Welcome → three questions → your match → ready**.

- **Budget** sets the starting amount for the draft.
- **Goal** picks the product directly:

  | Goal | Match | Alternative |
  | --- | --- | --- |
  | Swap tokens | Swap | Smart Recurring |
  | Build trading volume | Flash | Spot Grid |
  | Capture volatility | Spot Grid | Flash |
  | Earn funding yield | Hedge | Smart Wealth Pool |
  | Grow my wealth | Smart Recurring (low risk) or Smart Wealth Pool | the other one |

- **Risk** chooses between a paced plan and a portfolio for wealth goals, and is shown on every match.

The match page shows an animated walkthrough, the product’s type, risk, starting minimum and what to watch out for. The final step opens the product with your amount filled in. Nothing is created, signed or authorized by the Guide itself.

### Swap

- Pick supported SoDEX Spot and Wealth tokens and preview the amount you may receive.
- See the order-book route and estimated fees before signing. Pairs without USDC route through USDC.
- Move USDC between ValueChain EVM funding, Spot and Perps with Transfer.
- Review balances in donut or treemap views from Portfolio Details.

### Bots

- **Flash.** Short BTC and ETH rounds of up to 15 minutes that build turnover, with the net cost per 10K traded shown up front. A paper mode runs against live market data.
- **Grid.** Post-only levels around an anchor with volatility-based spacing and reduce-only take profit. Choose a timed or continuous run and preview levels, costs and margin.
- **Hedge** *(in development).* Pairs a Spot long with a Perps short to collect funding. Discovery of candidate markets is live; execution is not connected yet.

Monitor active runs, pause, resume or close positions, and review completed sessions sorted by close time or net PnL. Live execution for Grid requires explicit enablement and authenticated workers.

### Wealth

- Browse preset baskets covering crypto, tokenized stocks and funds, and SSI index tokens, filtered by category or risk.
- Build a custom basket of up to 10 assets, including up to five Spot assets, with weights that total 100%.
- Choose a **Smart Wealth Pool**: a USDC reserve plus target weights, rebalanced as markets drift.
- Set up **recurring purchases** through SoDEX native DCA where supported, reviewing schedule and minimums before confirming.
- Track allocations, invested amounts and recurring plans in My Investments.

### Explore

The **+** tab opens Explore, a gallery of upcoming tools. Each card shows a preview of the screen it will become: **News, Markets, Calendar, Funding, Research and AI Trade**. They are marked *In development*. The Guide can be pinned from here, and up to two optional tabs can be open at once.

### Blind Boxes

Trading volume through Sonuki earns Blind Boxes in four tiers: **Common, Uncommon, Rare and Super Rare**. The collection shows progress toward the next box, how many of each tier you hold, and lets you open, merge ten boxes into the next tier, send one to another address, or trade on ValueMint. Claiming shows a celebration screen with a shortcut to your collection.

### Sonuki companion

The mascot in the bottom-left corner appears on every page, with or without a connected wallet.

- App notices and console messages become one short line in Sonuki’s voice. Technical details such as stack traces, file paths and network codes are never repeated; a failed request simply becomes *“Couldn’t reach the server, pal. Trying again shortly.”*
- Its mood follows your activity and it dozes off when you are away.
- Click Sonuki to leave feedback. Notes stay in your browser; nothing is uploaded.

---

## Screenshots

| Swap | Bots | Wealth |
| --- | --- | --- |
| <img src="screenshots/swap.png" alt="Swap" width="280"> | <img src="screenshots/perps.png" alt="Bots" width="280"> | <img src="screenshots/wealth.png" alt="Wealth" width="280"> |

---

## Data and safety

- **Your wallet signs everything.** Sonuki never holds funds, private keys or seed phrases. Trading permissions and Builder fee approvals are requested explicitly and can be reviewed in Wallet setup.
- **Real data or nothing.** Market prices, counts and funding come from SoDEX public APIs. Where verified data is not available, Sonuki shows an empty state rather than an estimate.
- **Simulation is labelled.** Demo Wallet activity, paper trading and illustrations are always marked and never mixed with real results.
- **Rankings are opt-in.** Leaderboards use anonymous aliases and only verified, reconciled records.
- **Local by default.** Guide progress, tab choices and companion notes are stored in your browser only.

---

## SoDEX references

- [Perps trading](https://docs.sodex.com/for-developers/developers/trading/perp-trading)
- [Perps REST API](https://docs.sodex.com/for-developers/api-reference/trading-api/rest-v1/sodex-rest-perps-api)
- [Builder Codes](https://docs.sodex.com/for-developers/developers/trading/builder-codes-in-trading)
- [Rewards and Treasure Boxes](https://docs.sodex.com/for-developers/developers/rewards)

## Disclaimer

Sonuki is provided as is, for informational and educational purposes. It is not financial advice. Digital assets are volatile, leveraged products can lose more than you expect, and funding rates change. Always review every order before you sign it.

Built with Next.js, React, wagmi, viem and RainbowKit.
