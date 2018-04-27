There are a few basic concepts to introduce before we start:

## Dates
Dates are always provided in **UTC**. Any data which has been imported from other sources has had its dates converted (if necessary) to UTC before it was saved. The services I have written all require dates to be forced to UTC with the system property "-Duser.timezone=UTC".

## Prices
There are only two representations of prices currently available, candles and ticks. 

### Price Candles
Prices are represented by the *IPriceCandle* interface. This interface encapsulates a classic price candle:

```java
interface IPriceCandle {

   int getBidOpenPrice();
   int getBidHighPrice();
   int getBidLowPrice();
   int getBidClosePrice();

   int getAskOpenPrice();
   int getAskHighPrice();
   int getAskLowPrice();
   int getAskClosePrice();

   int getMidOpenPrice();
   int getMidHighPrice();
   int getMidLowPrice();
   int getMidClosePrice();

   int getDecimalPlaces();

   long getOpenTime();
   long getCloseTime();
}
```

Although bid and ask are specified, most historic price candle data is only available with mid prices (in which case the bid and ask values will both return the mid). Times are UTC millisecond timestamps.

### Decimals
You will notice that all decimal prices are passed around as integers with an associated number of decimal places.
* An integer and a byte take up 5 bytes of memory and are sufficient to represent any 9 digit number with an aribrary decimal point.
* A double (8 bytes) or a float (4 bytes) are the next best alternative, but are subject to arbitrary loss of precision when storing them and especially when performing arithmetic operations.
* A BigDecimal (40 bytes **minimum**) provides excellent accuracy but the cost in terms of memory footprint and arithmetic operation speed is much worse than native types.

### Price Ticks
Price ticks are represented by the *ITickPriceCandle* interface. Although price ticks are much simpler than price candles, they still implement the *IPriceCandle* interface for convenience, allowing you to use the wealth of the supporting classes available for price candles with ticks.

```java
interface ITickPriceCandle extends IPriceCandle {

   long getTimestamp();
   int getMidPrice();
   int getBidPrice();
   int getAskPrice();
}
```

## Trading Platform
The trading platform provides all the functionality necessary to trade through the **ITradingPlatform** interface. It provides the following services:

* **IAccountService** - Account management
* **IStreamingService** - Live streaming price ticks
* **IPositionService** - View account status, open and close trades
* **IHistoryService** - Access historic prices ticks/candles

```java
interface ITradingPlatform {

   IAccountService getAccountService();
   IStreamingService getStreamingService();
   IPositionService getPositionService();
   IHistoryService getHistoryService();
}
```

There are currently four implementations of the trading platform, with various levels of support:

* **IgTradingPlatform** - trading and streaming prices for use with an IG Index account.
* **FxcmTradingPlatform** - trading and streaming prices for use with an FXCM account.
* **OandaTradingPlatform** - trading and streaming prices for use with an OANDA account.
* **AtTradingPlatform** - historic and streaming prices for use with an ActiveTick account.
* **BacktestTradingPlatform** - trading, historic and streaming prices for backtesting!

### Streaming Service
The first step to writing an automated trading application is get access to real-time prices. The **IStreamingService** provides a means of subscribing to the various instruments available and listen to the price ticks.

### Position Service
Once you have access to the live price ticks for your chosen instruments, you will want to be able to trade them. The **IPositionService** provides access to the current account status, including existing positions. It also allows you to place orders and open and close trades. 

### Account Service
This service provides access to your account details including balance and margin. Make sure to regularly check balance and especially margin to ensure you have sufficient capital to place additional trades.

### History Service
When you need to access historic price data for any given instrument, you can access it via the **IHistoryService**. Be aware of the available date ranges and and limitations on the amount of data you can access through the history service for a given provider.

> For example, IG Index is particularly poor at providing historic data, with severe limits on the amount of data that can be accessed each month!