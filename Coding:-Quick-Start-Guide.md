There are a few basic concepts to introduce before we start:

### Dates
Dates are always provided in **UTC**. Any data which has been imported from other sources has had its dates converted (if necessary) to UTC before it was saved. The services I have written all require dates to be forced to UTC with the system property "-Duser.timezone=UTC".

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

Although bid and ask are specified, it is important to note that most price candle data only consists of mid prices (in which case the bid and ask values will both return the mid). Times are UTC timestamps in milliseconds.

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

