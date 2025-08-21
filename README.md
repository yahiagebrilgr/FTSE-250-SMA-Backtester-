Title of this project: Backtesting a Dual Moving Average Crossover Strategy on FTSE 250 Stocks

Aim:
The aim of this project is to build and critically evaluate a quantitative trading strategy from scratch. It applies some of the data handling and model validation techniques I learned from recent data science courses, like the Kaggle Intermediate Machine Learning module, to a real-world financial problem.

Strategy:
I'll be testing a classic trend-following strategy called the Dual Moving Average Crossover. The logic is to be invested in the market when the trend is positive and move to the safety of cash when the trend turns negative.

A short-term Simple Moving Average (SMA), like 50 days, captures recent price action, while a long-term SMA shows the established trend.
When the short-term SMA crosses Above the long-term SMA, it signals that momentum is turning positive, which is a potential "buy" signal. When it crosses below, it suggeststhe trend is failing, which is a potential "sell" signal. 

Plan of how this project was tackled:
The problem is broken down into six main steps:
1. Setup and Data Download: Import libraries and get historical price data.
2. Parameter Optimisation: Find the best moving average windows to use
3. Signal Generation: Calculate the buy/sell signals based on the optimal parameters.
4. Backtesting Simulation: Simulate the trades and build a history of the portfolio's value.
5. Performance Analysis: Calculate key metrics to judge the strategy's performance and risk.
6. Visualisation: Create a dashboard of plots to clearly see the results.

The script will output the final performance figures for the strategy and display a series of charts showing the portfolio's growth, risk, and volatility.

Analysis: 
After running the backtest, the results show a clear trade-off between generating returns and managing risk. This is the Graph-by-Graph Analysis:
1. Portfolio Value: The top chart clearly shows the strategy (blue line)underperforming the simple Buy and Hold benchmark (orange line). While the strategy successfully protected capital during the 2020 crash, it remainedtoo defensive and missed the subsequent market recovery, ending the period with a lower value.

2. Distribution of Daily Returns: The histogram confirms the strategy's low-risk nature. The returns are tightly clustered around zero, forming a tall, narrow peak. This means large daily losses are rare, but so are large daily gains.

3. Portfolio Drawdown: This chart highlights the strategy's biggest strength. Its maximum loss from a peak was around 25-30%, whereas the benchmark likely suffered a much larger drop in 2020. However, it also shows the strategy endures long, shallow drawdowns in choppy markets (e.g. 2021-2024).
   
4. Rolling Volatility: This shows that the strategy's risk level isn't constant. Volatility spiked significantly in 2021 and again in 2023-24, corresponding to the periods where the drawdown chart shows the strategy was struggling. This suggests the strategy is not well-suited to those market conditions.

Conclusion and review:
So, this simple trend-following strategy isn't great for making money in these market conditions. It's too slow to react, so it gets "whipsawed" in markets that
are moving sideways, it's tricked into buying high and selling low.

To improve it, I'd look into a few things:
 1.  Use Faster Signals: Instead of a Simple Moving Average, I could try Exponential Moving Average (EMA), which reacts more quickly to recent price changes.
 2.  Add a "Choppiness" Filter: The strategy's main weakness is getting tricked in messy, sideways markets. I could add a rule using an indicator like the Average True Range (ATR) to measure volatility. The new rule would be: "only trade if the market is trending clearly, otherwise, just stay in cash".
 3.   Add Another Factor: Right now, this is all based on price momentum. A better approach would be to add a "value" check. For example, only buy a stock if it's trending up AND it looks cheap based on something like its P/E ratio.
