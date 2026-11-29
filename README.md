# StrategyLab

A simple web app that shows beginners whether a basic stock trading rule would have actually made money, compared to just buying a stock and holding it.

## The Problem

Many beginners interested in quantitative finance struggle to understand how trading strategies work and how to evaluate their effectiveness. They often lack an accessible way to learn trading concepts and understand whether a strategy would have performed well using historical market data.

I wanted something where you could pick a company you've heard of, run a strategy on its real past prices, and get the answer in plain English and dollars instead of a wall of finance jargon.

## How It Works

You pick a company, a date range, and how much pretend money to start with. Then the app:

1. Downloads the stock's daily prices from Yahoo Finance.
2. Works out two moving averages: by default the average price over the last 20 days and over the last 50 days. You can change both with the sliders in the sidebar.
3. Buys when the short-term average goes above the long-term one (prices have been going up), and sells when it drops back below (prices have been going down).
4. Replays the whole date range day by day with your pretend money. It trades the day *after* a signal, since in real life you only see the closing price once the market's already closed. It also only buys whole shares.
5. Does the same thing for "buy and hold" (buy on day one, never sell) so you have something to compare against.
6. Shows where your money ended up, a few risk numbers, and two charts, with short explanations for anyone new to investing.

![System diagram](docs/system_diagram.png)

I split the code up so each file does one thing:

- `src/data.py`: downloads prices, looks up company names, and has the list of companies for the dropdown
- `src/strategy.py`: moving averages and the buy/sell signal
- `src/backtest.py`: simulates the strategy and buy-and-hold
- `src/metrics.py`: total return, volatility, and max drawdown
- `src/charts.py`: the two Plotly charts
- `src/main.py`: the Streamlit page that ties it all together

## Tech Stack

- **Language:** Python (3.11 or newer)
- **Libraries:** pandas, yfinance, Plotly, Streamlit
- **External data:** Yahoo Finance, through the yfinance library. You don't need an account or API key. It gives back a pandas DataFrame with one row per trading day.
- **Data storage:** Nothing is saved to disk. Prices are downloaded each time you run a backtest and kept in memory while the app is running.
- **Tools:** VS Code, Git, GitHub

## Setup

You'll need Python 3.11 or newer and an internet connection.

1. Clone the repo and go into the folder:
   ```
   git clone https://github.com/charvikreddygunda/StratLabs.git
   cd StratLabs
   ```
2. Install the libraries:
   ```
   pip3 install -r requirements.txt
   ```
   (If `pip3` doesn't work, try `python3 -m pip install -r requirements.txt`.)
3. Start the app from the `StratLabs` folder:
   ```
   streamlit run src/main.py
   ```
4. It should open in your browser at `http://localhost:8501`. If it doesn't, just go to that address.
5. Pick a company and dates in the sidebar and hit **Run backtest**.

## Example

I ran it with Apple, from 2024-11-29 to 2026-11-29, starting with $10,000, using the default 20-day and 50-day averages.
To get the same results, set those exact dates in the sidebar. The default dates
move with today's date, so the numbers change if you leave them as they are.

- Following the trend: $10,000 → $12,274 (+22.7%, volatility 18.7%)
- Buying and holding: $10,000 → $15,170 (+51.7%, volatility 28.8%)
- The app said: "Buying and holding ended $2,896 ahead of following the trend."

So buy and hold made more money, but the trend rule was a smoother ride because it sat in cash during some of the drops.

It also handles bad input without crashing. For example:
- A fake ticker like `ZZZZZ` shows "No data found for ZZZZZ..."
- $100 of starting cash for Apple says you need at least one share's price
- A date range that's only a week long asks you to pick a longer range
- Setting the short-term slider higher than the long-term one says the short-term average needs fewer days

## Roadmap

**Done**
- [x] Download historical stock prices with yfinance
- [x] Calculate 20-day and 50-day moving averages
- [x] Turn the moving-average crossovers into buy/sell signals
- [x] Backtest the strategy (whole shares, no look-ahead bias)
- [x] Compare against buy-and-hold
- [x] Calculate total return, volatility, and max drawdown
- [x] Build the Streamlit dashboard with charts
- [x] Add beginner explanations, a company dropdown, and error messages for bad input
- [x] Let users pick their own moving-average windows (Schedule feature)

**Next (future ideas)**
- [ ] Add unit tests
- [ ] Add more strategies like RSI and MACD
- [ ] Compare multiple stocks at once
- [ ] Let users download a report of their results

## Demo

Video walkthrough: https://www.youtube.com/watch?v=ljqirb867Xc




