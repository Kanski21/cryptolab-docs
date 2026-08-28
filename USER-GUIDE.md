# How to use CryptoLab

*Every screen in the platform, in plain language*

Every screen in the platform, in plain language: what it shows, what to do with it, and what it deliberately will not do for you. Written in English so that one version stays correct for everyone.

**Live platform:** https://cryptolabhq.com · **Version 1.0** · [Download as PDF](CryptoLab-User-Guide.pdf)

---

> **Read this part, even if you skip the rest**
>
> CryptoLab is an analysis tool. It never holds your money, never trades for you, and never tells you what to buy. Everything it shows is a calculation from public market data. The decision, and the loss, are yours. Some signals lose: the platform shows those too, on purpose.

---

## 1 · Getting started in five minutes

There is nothing to install and nothing to connect. You need an email address and about five minutes.

1. **Create an account and confirm your email.** The confirmation link is valid for 24 hours. If it does not arrive, check the spam folder, and if it is not there either, write to `support@cryptolabhq.com`.
2. **Tell the platform how much money you are working with.** The first time you open *Today* it asks for two numbers: your capital, and how much of it you are willing to lose on a single trade. Both stay on your account and are used only to turn percentages into amounts you recognise. If you skip the question it assumes 1,000: enough to see how the screen works, not enough to act on.
3. **Pick the coins you care about.** A new account starts with the most-traded pairs already on the list. You can add and remove pairs in *Overview*; how many you may watch at once depends on your plan.
4. **Read Today once a day.** That is the whole routine. Everything else in the platform exists to explain or refine what that screen tells you.

> **You cannot break anything.** No screen in the platform spends money or places a real order. The worst you can do is train a model badly, and you can delete it and train another.

---

## 2 · Today

*The one screen most people need.*

Every coin you watch gets a card. Each card is a finished plan, priced in your own money rather than in percentages, and it answers four questions in order.

![A Today card: entry, stop, target, size, and the two outcomes in money](today-card.svg)

*One card. The four numbers on the left of each row are the plan; the line underneath is what the two outcomes cost and pay, in your own currency, with fees already taken off.*

- **Buy at a price up to…**: The entry. Above this price the plan no longer makes sense, because the distance to the exit becomes too wide for the reward.
- **Get out if it goes wrong**: The stop. The price at which the idea has been proven wrong and staying in only costs more. This is the number people delete from their plan and then regret.
- **Take the profit**: The target. Not a prediction: a level where the reward justifies the risk you took.
- **Size**: How much to put in. Worked out backwards: from what you are willing to lose and how far the stop sits, not from how confident anyone feels.

Under the four numbers the card states the two outcomes in money (what the mistake costs and what the plan pays) with exchange fees already deducted. A card that says `WAIT` is doing its job: on most days, for most coins, there is no good entry, and saying so is more useful than inventing one.

![The size is what you are willing to lose divided by how far the stop sits](sizing.svg)

*Where the size comes from. It is a division, not an opinion, which is why a tighter stop produces a larger position and a wider one produces a smaller position, at exactly the same level of confidence.*

### The confidence dots

Three dots next to the action show how strong the case is. They are not a probability of profit. They say how far the current situation is from the middle of the model's uncertainty: one dot means "barely worth mentioning", three means "as clear as this model gets". A three-dot signal still loses sometimes.

### Why the screen sometimes says nothing at all

If none of your coins has a workable entry, Today says so in one sentence and shows the cards as waiting. Waiting is a position too, and the only free one.

---

## 3 · Overview

*All your pairs at a glance, and where you add new ones.*

A tile per watched pair: last price, change over 24 hours, and the current reading. This is the screen for adding and removing pairs. The full exchange list is searchable: every USDT market on Binance is there, ordered by turnover.

> **About very small coins.** Pairs with almost no daily turnover stay in the list and you can add them, but the platform will not pick them for you. On a market that thin the candles have gaps and the spread eats the plan, so a confident-looking number would be a confident-looking mistake.

---

## 4 · Chart

*The same plan, drawn on the price.*

Pick any pair from the dropdown: the ones you watch are listed first, then every other market on the exchange. You are not limited to your own list here: looking at a chart costs nothing.

- **The plan lines.** Entry, stop and target drawn across the price, with the zones between them shaded green and red so the shape of the trade is visible without reading numbers.
- **Volume.** The bars under the candles. A move on thin volume is a move fewer people agreed with.
- **Past signals.** Triangles where earlier signals closed, marked by outcome. The ones that lost are drawn exactly like the ones that won: a chart showing only the winners is an advertisement, not a record.
- **The plain-language reading.** Underneath, five short rows saying what the indicators currently mean, in words rather than in acronyms.

The timeframe selector changes the candle size. A shorter timeframe means more signals and more noise; a longer one means fewer and slower. One hour is a reasonable default for someone who checks in daily.

---

## 5 · Model

*Teaching the platform on one pair.*

The plans on Today come from a model that has been trained on that pair's own history. Training is one button: choose the pair and the timeframe, press train, and wait. What comes back is a set of quality numbers, and they are worth understanding before you trust anything built on them.

- **AUC**: How well the model separates the cases it should act on from the ones it should not. 0.5 means it is guessing. Anything above about 0.55 on unseen data is genuinely useful; above 0.7 on crypto price data usually means something has leaked into the training set rather than that you have found gold.
- **Walk-forward**: The honest test. The model is trained on an early slice of the history and asked about the next slice, repeatedly, always forward in time. A model that looks good in training and poor here has memorised the past instead of learning from it.
- **Samples**: How many candles it learned from. Too few and the numbers above mean nothing, however good they look.

Retrain when the market has clearly changed character, or every few weeks. Each plan allows a certain number of trained models and a certain number of trainings per day, because training is the heaviest thing the server does.

---

## 6 · Backtest

*What would have happened, honestly measured.*

A backtest replays the strategy over past data and reports what it would have done. Fees and slippage are included, because a strategy that is profitable only before costs is not profitable.

- **Return**: what the strategy made, next to what simply buying and holding would have made over the same period. If holding wins, the strategy is not earning its complexity.
- **Maximum drawdown**: the worst fall from a peak. This is the number that decides whether you could actually have stayed in the strategy, as opposed to whether it worked on paper.
- **Hit rate**: the share of trades that won. A low hit rate is not automatically bad: if the winners are much larger than the losers, a strategy that is right 40% of the time still makes money.
- **Number of trades**: a beautiful result from six trades is luck. Look for a few dozen at minimum.

> **The honest caveat.** A backtest tells you about the past on that pair, in those conditions. It is evidence, not a promise. The most common way to fool yourself is to keep adjusting settings until the past looks wonderful.

---

## 7 · Signals

*Being told, instead of watching.*

The signal engine checks your watched pairs on a schedule and records a signal when the conditions of a plan are met. Every signal closes itself (at the target, at the stop, or by expiry) so the statistics include the ones that did not work.

![A signal is emitted, stays open, closes at target stop or expiry, and is counted either way](signal-life.svg)

*The life of one signal. Nobody edits it once it is out, and nothing is removed for having gone badly.*

### Results

The record of every signal that has closed: what it proposed, what happened, and the running totals. This is the tab to look at before you believe anything else in the platform.

### Settings

How strict the engine is, which timeframes it watches, and how many signals a day it may produce. A stricter setting gives fewer and better signals; a looser one gives more of everything, including mistakes.

### Why the threshold does not move to produce more signals

A signal is only recorded when the model's confidence clears a set line. That line is a measurement, not a dial. It would be easy to lower it on a quiet day and watch the screen fill up, and that is exactly why it stays where it is.

![Lowering the bar buys more signals and spends the record; leaving it keeps the numbers meaningful](threshold.svg)

Lowering the threshold does two things at once: it produces more signals *and* it produces worse ones. Once both have happened, the hit rate you see afterwards can no longer tell you which of the two you are looking at. The measurement has been spent to buy activity.

> **The rule this platform follows.** A threshold changes only after enough signals have closed to compare before and after, on the order of two hundred, not a dozen. Until then, a quiet day is reported as a quiet day. A platform that finds something to do every day is not reading the market; it is reading its own settings.

The same applies to what you should judge the platform by. One card is not evidence, and neither is one good week. The number that means something is the outcome of every signal over a long enough stretch, which is why every one of them closes itself, counts, and stays visible whether it won or lost.

### Channels: Telegram and webhooks

Signals can leave the platform. Connecting Telegram takes three steps:

1. Press **Connect Telegram**. You get a one-time code, valid for fifteen minutes.
2. Open the platform's bot in Telegram and send it `/start <your code>`.
3. The bot recognises the code, links it to your account, and confirms. From then on signals arrive as messages.

A webhook sends the same signal as JSON to an address you control, useful for Discord, or for your own tools. The address must begin with `https://`, and it is masked when displayed back to you.

Channels outside the platform are part of the paid tiers. On the free plan signals appear here only.

---

## 8 · Scanner

*Finding something you were not already watching.*

The scanner sweeps the market for three things: coins newly listed, unusual jumps in volume, and prices breaking out of a range. It reports what it actually managed to cover, not just what it found: if the exchange was slow and half the market was not checked, it says so.

Treat a scanner result as a question, not an answer. The right next step is to open it in Chart and look, not to act on the row.

---

## 9 · On-chain

*Coins that never reach a big exchange.*

Some tokens only trade on decentralised venues. The on-chain tab tracks those: Virtuals agents, Trenchor tokens, and DEX pairs you add yourself. Once added they behave like any other symbol: chart, model, backtest.

> **Expect worse data.** On-chain markets are thinner and younger. A token still on a bonding curve has no candles at all and cannot be analysed. Where the data is poor, the platform says so instead of filling the gap with a guess.

On-chain access is part of the higher tiers, because the data providers it depends on are rate-limited for the whole installation.

---

## 10 · Portfolio

*Practice trading, with fake money.*

The portfolio tab runs a simulated account: orders, positions, and a profit-and-loss record, all with money that does not exist. It is there to let you follow a strategy for a few weeks and find out whether you can actually stick to it before any of it is real.

There is also an emergency stop. When it is on, nothing opens a new position until you release it.

> **Your account has no route to real trading.** This is not a setting you might accidentally flip: client accounts are refused at the level of the code. The platform holds no money of yours and cannot place an order on your behalf.

---

## 11 · Research

*News about a coin, with sources, or not at all.*

The research panel asks a language model what is currently being said about a coin. Two rules govern it, and both exist because a confident paragraph of invented news is worse than silence.

- **Sources or nothing.** The answer only appears if it comes from a provider that actually searched the web and returned links. An answer with no sources is discarded rather than shown.
- **A spending ceiling.** Every request is estimated against a daily and a monthly cap before it is sent. When the cap is reached, the feature stops until the next period.

What comes back is background, not a recommendation: what happened, who reported it, when. Read the sources before you weigh the summary.

---

## 12 · Account, plans and languages

### Your account

The account page shows your plan, what you have used today, and your security settings, including two-factor authentication, which is worth turning on. It is also where you change your capital and risk figures.

### Plans

Plans differ in how many pairs you can watch, how many models you can keep, how many signals a day you get, whether signals may leave the platform, and whether on-chain data is included. Access is unlocked by holding the platform's token; the plans page shows how many.

There is a free tier that stays free, and a trial that gives you the real thing for three days without a card. After the trial the account remains: you simply see less of it.

### Languages

The interface is available in English, German, Spanish, French and Italian. The globe in the top bar switches it, and the choice is remembered. Legal documents stay in English, because a machine translation of a legal text carries more risk than benefit.

---

## 13 · Safety

> **What we will never ask you for**
>
> CryptoLab will **never** ask for a private key or a seed phrase, and will never ask for permission to move your tokens. Anyone asking for those in its name, including a site that looks exactly like this one, is robbing you. When wallet access arrives, the balance check is read-only and proves nothing more than that the address is yours.

![What the platform reads, and what it can never touch](custody.svg)

- The platform holds no money and offers no deposits or withdrawals.
- Nothing here is investment advice. It is a calculation made by rules you can inspect.
- Email from the platform comes only from `cryptolabhq.com`. Treat anything else as fake, however convincing.
- Turn on two-factor authentication. It is the single largest improvement you can make to your account's safety in one minute.

---

## 14 · Words you will meet

- **Pair**: What is traded against what. `SOLUSDT` means Solana priced in the dollar stablecoin USDT.
- **Candle**: One period of price, drawn as a body and two wicks: where it opened, closed, and the extremes in between.
- **Timeframe**: How long one candle covers. Shorter means more signals and more noise.
- **Stop**: The exit that limits the loss. The most important number in any plan.
- **Position size**: How much money goes into one trade. Derived from the stop distance and your risk figure, never guessed.
- **Drawdown**: How far an account has fallen from its high point.
- **Slippage**: The gap between the price you expected and the price you got. Larger on thin markets.
- **Liquidity**: How much can be traded without moving the price. Low liquidity is the reason a good-looking plan on a tiny coin often cannot be executed at all.
- **Breakout**: Price leaving a range it had been moving inside. Sometimes the start of a trend, often a false alarm.
- **Walk-forward**: Testing a model only on data recorded after the data it learned from. The difference between measuring and flattering yourself.

---

CryptoLab · [cryptolabhq.com](https://cryptolabhq.com) · support@cryptolabhq.com
