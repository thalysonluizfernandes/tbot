<p align="center"><img src="assets/cover.png" width="100%" alt="TH Promoções Gamer: real prices for gaming setups"></p>

# Tbot

A bot that finds gaming deals, checks whether the discount is real, and posts them on its own. It has been running every day since December 2026 for **TH Promoções Gamer**, a Brazilian deals channel.

**[Visit the channel's website](https://th-promocoes-gamer.vercel.app/)** (in Portuguese)

<p align="center"><img src="assets/tbot-run.webp" width="100%" alt="Terminal showing a Tbot run: four searches, a price history falling from R$ 642 to R$ 304, and one deal posted"></p>

<p align="center"><sub>A real run from December 25, translated: 348 products found, 5 kept, 1 posted.</sub></p>

> This page shows how the project works. The code lives in a private repository because the bot is in production.

## What it does

- **Deals:** every hour from 9 AM to 11 PM, it searches AliExpress and posts at most one deal on Telegram.
- **Videos:** three times a day, it creates a short video with script, voice-over, captions and music, then uploads it to YouTube.
- **Alerts:** if a run fails, it lets me know.

## How it works

```mermaid
flowchart TD
    A[Search AliExpress] --> B{Good rating and sales?}
    B -- no --> X[Discard]
    B -- yes --> C[Compare with price history]
    C --> D[Estimate import tax]
    D --> E[Post on Telegram]
    C --> F[Pick 3 products for the video]
    F --> G[Script, voice and animation]
    G --> H[Upload to YouTube]
```

## Problems it solves

**Fake discounts.** Almost everything in the store shows up as 50% off. The bot remembers the prices it has seen and only calls something a deal if the price really dropped or the discount is well above normal for that category.

**Hidden taxes.** The store price isn't always what you pay. Every deal comes with an import tax estimate based on the latest dollar rate.

**Power cuts in the middle of a post.** Every post is logged in the database before it goes out. When the computer comes back, the bot knows where it stopped and doesn't post the same thing twice.

## Tech stack

| Part | Tools |
|---|---|
| Bot | Python, SQLite |
| Video | Remotion, React, TypeScript |
| Voice | ElevenLabs |
| Publishing | AliExpress, Telegram and YouTube APIs |
| Website | Vercel |

## Who makes it

Built by [Thales](https://github.com/thalysonluizfernandes), a software engineering student. I decide what to build, set the rules and approve every change. The code is written with Claude Code.

Some product links posted on the channel are affiliate links.
