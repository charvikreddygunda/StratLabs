# StrategyLab: Eisenhower Matrix

|  | Urgent | Not Urgent |
|---|---|---|
| **Important** | **Do – Your MVP**<br><br>- Retrieve historical stock prices for one selected stock.<br>- Calculate moving averages and generate buy/sell signals.<br>- Build a backtesting engine to simulate trades.<br>- Compare the strategy against buy-and-hold.<br>- Display performance charts and key metrics, including total return, volatility, and maximum drawdown.<br>- Explain trading concepts and results in plain English for beginners. | **Schedule – For V2.0+**<br><br>- Add more trading strategies, such as RSI and MACD.<br>- Support multiple stocks and portfolio comparisons.<br>- Allow users to customize strategy parameters.<br>- Add downloadable backtesting reports.<br>- Include additional performance metrics. |
| **Not Important** | **Delegate – Use a library**<br><br>- Use `yfinance` to retrieve historical stock data.<br>- Use `pandas` for data processing and calculations.<br>- Use Plotly to create interactive charts.<br>- Use Streamlit to build the web dashboard. | **Delete – Cut it**<br><br>- Add real-money trading and brokerage integration.<br>- Build user accounts and login functionality.<br>- Create a custom database for users and trades.<br>- Add AI-generated stock price predictions.<br>- Build a separate mobile application. |

## Changes from the original plan

- **Moved beginner explanations into the MVP.** My problem statement is about helping beginners understand strategies, and once the dashboard was working I realized the numbers alone wouldn't mean anything to someone new. So plain-English explanations, hover tips, and a company dropdown became part of the MVP.
- **Dropped NumPy.** pandas handled every calculation I needed (and uses NumPy under the hood), so I never imported NumPy directly.
- **Dropped testing tools for now.** I tested each piece by hand as I built it (good tickers, bad tickers, empty input, too little cash, short date ranges). Formal unit tests are on the README roadmap for later.
- **Schedule feature picked:** customizable strategy parameters (choosing the moving-average windows).