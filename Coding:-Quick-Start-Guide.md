There are a few basic concepts to introduce before we start:

### Dates
Dates are always provided in **UTC**. Any data which has been imported from other sources has had its dates converted (if necessary) to UTC before it was saved. The services I have written all require dates to be forced to UTC with the system property "-Duser.timezone=UTC".

### Prices
Prices are represented by the IPriceCandle interface. This interface encapsulates a classic price candle:

* Open Time
* Open Price (Bid & Ask)
* High Price (Bid & Ask)
* Low Price (Bid & Ask)
* Close Price (Bid & Ask)
* Close Time

### Decimals
You will notice that all decimal prices are passed around as integers with an associated number of decimal places. This is because integers are easier to process and have no loss of accuracy. There were two alternatives to this approach. The first was to use floats or doubles, however both suffer from arbitrary loss of precision. The second was to use BigDecimals which are accurate, however the cost in terms of memory and slow arithmetic operations make them unusable.
