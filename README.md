![CryptoLab](banner.jpg)

# CryptoLab

**Crypto market analysis that returns one readable trade plan per coin:**
entry, stop, target and position size in your own money, with exchange fees
already deducted.

Live platform: **[cryptolabhq.com](https://cryptolabhq.com)**

---

## Documents

| Document | What is in it |
|---|---|
| **[Product roadmap](ROADMAP.md)** | What the platform does today, the four phases ahead, and the rules that do not change on the way. |
| **[User guide](USER-GUIDE.md)** | Every screen in the platform, in plain language. |

**On a phone, read the Markdown versions above.** GitHub's mobile viewer
opens a PDF as a preview and often shows only the first page; the Markdown
files render in full on any screen.

To keep or forward a copy, download the PDF:
[user guide](https://raw.githubusercontent.com/Kanski21/cryptolab-docs/main/CryptoLab-User-Guide.pdf) ·
[roadmap](https://raw.githubusercontent.com/Kanski21/cryptolab-docs/main/CryptoLab-Roadmap.pdf).
The same two files are served straight from the platform, which opens
correctly on a phone as well:
[cryptolabhq.com/docs/user-guide.pdf](https://cryptolabhq.com/docs/user-guide.pdf) ·
[cryptolabhq.com/docs/roadmap.pdf](https://cryptolabhq.com/docs/roadmap.pdf).

---

## What CryptoLab is

CryptoLab reads public market data and turns it into a finished plan: what
price to enter at, where to get out if it goes wrong, where to take profit,
and how much money to put in, sized backwards from what the user is willing
to lose.

- **Coverage**: every USDT spot market on Binance and the Hyperliquid
  perpetuals, about 1,150 symbols reachable.
- **Signals**: emitted against trained models, closed by target, stop or
  expiry, and counted into a published record either way. Losing signals stay
  in the record.
- **Interface**: five languages from one source text; charts drawn in the
  browser, no third-party scripts.
- **Integrations**: a documented HTTP API with per-user keys, and an agent
  skill submitted to the [Bankr catalogue](https://github.com/BankrBot/skills).

## What CryptoLab does not do

It does not hold funds, accept deposits, trade on anyone's behalf, or give
investment advice. There is no route from a user account to live trading:
that is a property of the code, not a setting. Everything it shows is a
calculation from public data by rules the user can inspect.

**No token has been created.** There is no contract, no address and no sale.
The token described in the roadmap is an intention, not an offer, and nothing
in it is a promise of value or return.

---

## This repository

These documents are generated from the platform's own pages, so the text here
and the text a signed-in user reads are the same text. Nothing is written
twice and nothing can quietly drift out of date.
