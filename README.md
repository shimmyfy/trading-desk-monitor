# Trading Desk Monitor
Trading desk simulator with risk limits, PE alerts and live P&L

Insightful and offline trading desk simulator that blocks risky trades before I make them. Live news shocks, PE alerts and hard exposure limits on a $20m book.

**[▶ Open the live demo](https://shimmyfy.github.io/trading-desk-monitor)**

![Trading Desk Monitor](screenshot.png)

## Why I built it
In an AmplifyME hedge fund simulation I ran a $20m book and finished up 0.2%, with a Sharpe ratio of 0.03. I was barely paid for the risk I took. In an earlier trading game, most of my gain came from one long position in Gold. My conviction paid off, but it was luck, not process.

So I built the discipline into a tool. I designed the tool and its rules. Built it in collaboration with Claude Code and that's how I got introduced to the world of "vibe coding".

## What it does
🛡️ **Hard risk limits:** Any trade above 5% single position, 150% gross or 100% net exposure is rejected.  
📰 **Live news shocks:** A rotating feed of 15 headlines moves 6 assets. Hit names jump to the top.  
📉 **PE alerts:** It flags a stock when its PE falls more than 10% below its benchmark.  
⚖️ **Order flow read:** Buying versus selling pressure, from "two way" to "real buying pressure".  
💱 **Two way quotes:** Bid and ask with an adjustable spread.  
📊 **Portfolio and P&L:** Positions, unrealised P&L, gross and net exposure in real time.  


## How to run it
Click the live demo, or download `index.html` and open it in any browser. No install, no internet needed.

## Limits and what I'd improve next
➤ Long only. Shorting is turned off to keep it simple.  
➤ Prices are simulated, not live market data.  
➤ Next: connect real prices, allow shorting, and add a Sharpe ratio tracker.  
