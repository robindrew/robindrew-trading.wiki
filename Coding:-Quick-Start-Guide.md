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
You will notice that all decimal prices are passed around as integers with an associated number of decimal places.
* An integer and a byte take up 5 bytes of memory and are sufficient to represent any 9 digit number with an aribrary decimal point.
* A double (8 bytes) or a float (4 bytes) are the next best alternative, but are subject to arbitrary loss of precision when storing them and especially when performing arithmetic operations.
* A BigDecimal (144 bytes) provides excellent accuracy but the cost in terms of memory footprint and arithmetic operation speed is orders of magnitude worse.

