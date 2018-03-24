The **ITradingPlatform** class provides an interface to the functionality of a trading provider's platform. It exposes the following functionality (where it is available/supported):

* Account Administration
* Open and Close Positions
* Historic Price Search
* Live Streaming Prices

As well as implementations for various providers, as you would expect there is an implementation for backtesting **BacktestTradingPlatform**. For more information see [Backtesting](https://github.com/robindrew/robindrew-trading/wiki/Coding:-Backtesting).

Currently there are two provider implementations:
* **IG Index** ([robindrew-trading-igindex](https://github.com/robindrew/robindrew-trading-igindex)).
* **Active Tick** ([robindrew-trading-activetick](https://github.com/robindrew/robindrew-trading-activetick)) (streaming and historic prices only).

An implementation for **FXCM** is under development.
