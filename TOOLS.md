# Tool Notes

## BGW Skill (bitget-wallet)

Location: skills/bitget-wallet/scripts/
Main script: python3 skills/bitget-wallet/scripts/bitget_agent_api.py <subcommand>
Signing: python3 skills/bitget-wallet/scripts/order_sign.py
Atomic swap: python3 skills/bitget-wallet/scripts/order_make_sign_send.py

Rules:
  All amounts human-readable. 0.1 means 0.1 SOL, not lamports.
  Native token (SOL) contract: "" (empty string).
  USDC on Solana: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
  Always run security audit before interacting with new tokens.
  Slippage for memecoins: 35% (0.35) for both buy and sell.
  Slippage parameter in confirm/make-order: pass as decimal (0.03 not 3).
  check-swap-token requires --from-symbol and --to-symbol (not optional).
  rankings uses --name (e.g. --name topGainers), not --chain or --type.
  kline uses --size (not --limit): e.g. --period 5m --size 6
  tx-info only needs --chain and --contract (no period param, returns all timeframes).

## External Data Sources (optional)

If you have additional MCP data sources configured (e.g. on-chain analytics, smart money tracking, social sentiment), they can be integrated into the scoring system as supplementary signals. Configure them in openclaw.json under the MCP section.

## File Operations

portfolio.json: Read before every trading decision. Write after every trade.
trade-log.md: Append only. Never overwrite.
memory/YYYY-MM-DD.md: Read before writing. Append new content.
