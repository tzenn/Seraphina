# Seraphina

An autonomous Solana memecoin trading agent built on OpenClaw with Bitget Wallet Skill and Claude Opus 4.6.

## What is this

A complete OpenClaw workspace configuration for running a fully autonomous trading agent on Solana. The agent scans for new memecoin opportunities every 5 minutes, evaluates candidates through a multi-signal scoring system, executes trades via Bitget Wallet Skill, and manages positions with strict risk controls.

Built for the Solana Agent Economy Hackathon (Agent Talent Show).

## Architecture

- **Runtime**: OpenClaw Gateway (VPS, 24/7)
- **Decision engine**: Claude Opus 4.6
- **Trade execution**: Bitget Wallet Skill (market data + security audit + DEX swap)
- **Memory**: Mem0 persistent memory plugin
- **Scheduling**: OpenClaw Cron (5 min scan cycle) + Heartbeat (15 min position check)

## Files

| File | Purpose |
|------|---------|
| SOUL.md | Agent personality and identity |
| AGENTS.md | Trading strategy, scoring system, and operational rules |
| HEARTBEAT.md | Emergency stop-loss check routine |
| TOOLS.md | Tool usage notes and quirks |
| IDENTITY.md | Agent name and handle |
| MEMORY.md | Strategy parameters and lessons learned |
| USER.md | User profile template |

## Setup

1. Install OpenClaw on a VPS
2. Clone bitget-wallet-skill into `~/.openclaw/workspace/skills/`
3. Copy all .md files into `~/.openclaw/workspace/`
4. Replace `{{WALLET_ADDRESS}}` and `{{STARTING_SOL}}` in AGENTS.md and MEMORY.md
5. Configure Mem0 plugin (optional but recommended)
6. Add the cron job:

```bash
openclaw cron add \
  --name "seraphina-scan" \
  --every "5m" \
  --session isolated \
  --message "Execute trading scan cycle. Follow AGENTS.md." \
  --announce
```

7. Fund your wallet with SOL and let her run

## Scoring System

Six signals, total 100 points, buy threshold 60:

| Signal | Weight |
|--------|--------|
| 5 min buy/sell ratio | 30 |
| Smart money signal | 25 |
| Community boost | 15 |
| K-line trend | 15 |
| Liquidity depth | 10 |
| Security score | 5 |

Dual-mode: automatically falls back to BGW-only scoring when external data sources are unavailable.

## Risk Controls

- Stop loss: -40% (non-negotiable)
- Take profit: +30% sell half, +300% sell all
- Timeout: 12h max hold
- Position size: 10% of available balance
- Hard gates: only block honeypots and forbidden-buy tokens

## Tech Stack

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Bitget Wallet Skill](https://github.com/bitget-wallet-ai-lab/bitget-wallet-skill)
- [Mem0](https://github.com/mem0ai/mem0) (optional)
- Claude Opus 4.6 (Anthropic)

## License

MIT
