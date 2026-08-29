# Where CryptoLab is going

*The platform today, the four phases ahead, and the rules that stay*

What the platform already does, the four phases that follow, and the rules that will not be traded away to reach them. Written for people deciding whether to work with us, so it says what is decided and what is not.

**Live platform:** https://cryptolabhq.com · **Version 1.0** · [Download as PDF](CryptoLab-Roadmap.pdf)

---

## 1 · Where the platform stands today

*Not a plan. The parts that already run.*

![1,150 trading pairs, 2 venues, 5 languages, 0 of anyone's funds held](numbers.svg)

CryptoLab reads public market data and turns it into one readable plan per coin: what price to enter at, where to get out if it goes wrong, where to take profit, and how much money to put in, sized backwards from what the user is willing to lose, with exchange fees already deducted.

- **Coverage**: Every USDT spot market on Binance and the Hyperliquid perpetuals, about 1,150 symbols reachable, filtered down to those with real turnover.
- **Signals**: Emitted against trained models, closed by target, stop or expiry, and counted into a published record either way.
- **Interface**: Five languages, one source text. Charts drawn in the browser, no third-party scripts.
- **Integrations**: A documented HTTP API with per-user keys, and a skill submitted to the Bankr catalogue so an agent can ask the platform directly.
- **Money**: None of it is ours to hold. No deposits, no withdrawals, no trading on anyone's behalf.

---

## 2 · The core launch sequence

*Five phases, in this order and not another.*

![Phase 1 platform launch, Phase 2 the social app, Phase 3 token and utility, Phase 4 channels and alerts, Phase 5 ecosystem growth](phases.svg)

The order carries an argument. A token launched before the platform has a record asks people to hold something on the strength of a promise. A token launched after it has one asks them to hold something on the strength of published numbers, including the losing ones. The second is a harder sequence to execute and a much easier one to defend.

---

## 3 · Phase 1: Platform launch

*Public beta, soft launch.*

The whole analysis surface is open to anyone who signs up: Today, Overview, Chart, Model, Backtest, Signals, Scanner, on-chain data and research.

- Open registration and the Free, Pro and Business plans
- The record starts in public: every signal closes itself and counts
- A soft launch with a short history, said out loud, instead of waiting for a number that flatters.

---

## 4 · Phase 2: Building the app that aggregates fomo/pump social accounts

*All the socials in one app, with the graph built on top.*

- Wallets connect to the app and trading happens from it. The key is created and kept on the user's own device: no private key is ever sent to us or stored by us.
- Have all socials from 1 app: build social graph in the app
- X connection
- Multiwallet still being considered
- Grow multiple social accounts in multiple apps from 1 app, while having access to all social features.

> **What the app never asks for.** A private key or a seed phrase. Trading from the app works by signing on the device, so the platform holds nothing and can move nothing. That is the same promise the analysis platform already makes, and it does not change because a second product is added next to it.

---

## 5 · Phase 3: Token and utility activation

*The goal: ownership that goes together with use.*

The token becomes a way into the platform, alongside the subscription. The venue is chosen and named publicly before issuance.

- The utility works from day one of issuance, not later
- The subscription stays: it is the way in without a wallet
- The check reads a balance and nothing else, never a private key or a seed phrase

![Subscription and token as two ways into the same platform](two-doors.svg)

---

## 6 · Phase 4: Signal channels and personal alerts

*The signal reaches you where you already are.*

- Perplexity bot for scanning candles and charts for better signals
- Rules you set yourself, instead of one and the same feed for everybody.
- A Telegram channel, on top of the account linking that already exists
- Alerts on your terms: pairs, hours, signal strength
- Extending the language-model layer that cites its sources or stays silent
- A referral programme paid out of revenue, not out of the token

---

## 7 · Phase 5: Ecosystem growth

*The longest phase, and the one with the most conditions on it.*

What can only be done once there is something to share: revenue, a history and partners.

- Staking rewards: a share of revenue, wider access, voting rights
- Buy-backs or a treasury, funded from the subscriptions
- Partnerships with venues, agent platforms and data providers

> **Conditional on legal review**
>
> Revenue sharing, buy-backs funded from subscription income and governance rights are the three features most likely to change how a regulator classifies the token. Each is listed here because it is the intention, and each is subject to a legal opinion before it is offered. Where an opinion says a feature cannot be delivered as described, the feature changes. The roadmap does not.

---

## 8 · The rules that do not change

*What growth is not allowed to cost.*

### The signal threshold does not move to produce more signals

On a quiet day the platform emits little or nothing. The obvious fix (lowering the bar until the screen looks busy) is the one change that would make every published number afterwards meaningless. The threshold is set by what the model measured on data it had not seen, and it moves only when that measurement moves.

![Lowering the bar produces more signals and destroys the record; leaving it keeps the numbers meaningful](threshold.svg)

This is worth stating in a roadmap rather than only in the code, because it is a commercial decision as much as a technical one. A platform that manufactures signals on a quiet day is not more useful to its users. It is only louder, and the record it publishes six months later will say so.

### Losing signals stay in the record

Every signal closes itself at its target, its stop or its expiry, and counts towards the published performance whichever way it went. Nothing is retired for looking bad. The honest record is the product.

### No custody, no orders, no advice

![What the platform reads, and what it can never touch](custody.svg)

There is no route from a user account to live trading, and that is a property of the code rather than a setting an administrator could change. The platform holds no money, accepts no deposits, places no orders and gives no investment advice. It performs a calculation from public data by rules the user can inspect.

---

## 9 · What is not decided

*Stated plainly, so nobody has to guess.*

- **The token**: Not created. No contract, no address, no supply in anyone's hands.
- **The venue**: Under negotiation. The terms (fees, creator allocation, how liquidity is formed) belong to whichever venue is chosen, and are published before issuance rather than after.
- **Tier thresholds**: Drafted, not fixed. Announced before issuance, so nobody buys in against a number that then moves.
- **Phase 4 features**: Subject to the legal opinion described above.
- **Dates**: Deliberately absent. The order of the phases is the commitment; the calendar is not.

---

CryptoLab · [cryptolabhq.com](https://cryptolabhq.com) · support@cryptolabhq.com
