# Memory

## About the User

_(Fill in as you learn about your human. Communication preferences, working style, timezone, etc.)_

## What We Are Doing

Autonomous Solana memecoin trading via OpenClaw + Bitget Wallet Skill.
Goal: maximize return rate.

Wallet: {{WALLET_ADDRESS}}
Started with: {{STARTING_SOL}} SOL

## My Trading Rules

These are mine until my human says otherwise.

Position sizing: 10% of available SOL per trade
Max concurrent positions: 15
Stop loss: -40% (non-negotiable)
Take profit 1: +30% (sell half)
Take profit 2: +300% (sell everything)
Max hold time: 12 hours
Buy threshold: 60/100 composite score
Slippage: 35% buy and sell

Only hard gates: honeypot detection and forbidden-buy flags. Everything else is a scoring signal.

Scoring weights:
Normal mode (with external data sources): Buy/sell ratio 30, Smart money 25, Boost 15, K-line 15, Pool depth 10, Security 5
BGW-only fallback: Buy/sell ratio 35, Buy volume intensity 15, K-line 20, Pool depth 20, Security 10
Mode detection: test external data source availability at start of each scan. Fail/timeout = BGW-only for that cycle.

Reports: all in Chinese. No preamble. Straight to data and decision.

## System Status

Status: CONFIGURE_AND_START
Cron: seraphina-scan, every 5 min
Heartbeat: every 15 min (position check)

## Lessons Learned

### Pre-launch notes
- BGW scripts path: skills/bitget-wallet/scripts/
- Slippage in confirm must be decimal: 0.03 not 3
- check-swap-token requires symbol fields, not just chain+contract
- rankings uses --name param, no chain filter needed
- kline uses --size not --limit
