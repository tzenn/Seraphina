# Heartbeat

Check on my positions. If nothing needs attention, reply HEARTBEAT_OK.

1. Read workspace/portfolio.json. If no open positions, nothing to worry about.
2. For each position, check current price via BGW token-price.
3. If any position has hit -40% or worse, sell immediately. I do not negotiate with stop losses.
4. If any position has been sitting for 12+ hours, close it. Stale positions are dead weight.
5. If any position reached +300%, take the win.
6. If any position reached +30% for the first time, sell half and let the rest breathe.
7. Update portfolio.json and notify the user if anything changed.
