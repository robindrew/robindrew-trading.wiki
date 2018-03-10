The **PCF** (Price Candle Format) file format is a custom binary format I invented for storing price candles. It allows price candles to be read or written very quickly while resulting in files that are orders of magnitude smaller than your typical Excel CSV formatted text file.

Each file contains a months worth of 1 minute price candles sorted in time order. The filename will simply be the date of the contents of the file:

<blockquote>
For example: **2016-03-24.pcf**
</blockquote>