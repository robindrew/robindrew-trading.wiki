In order to backtest any trading strategy you formulate, you need to have access to historic price data. You can then run your strategy against this data to find out how it would have performed over recent years, and identify and major issues in the algorithm.

Getting hold of historic data though is not that easy. There are many sources from which you can obtain the data, from expensive platforms such as Bloomberg, to free websites. The cheaper the data however, the more questionable the quality of the data. So far I have found the following free sources of data. If you decide to use them, I would strongly advise you attempt to verify the quality of the data, as I can not guarantee its accuracy:

### HistData.com
This site provides one minute ticks on the major currency pairs, indices and commodities. For a trivial fee, you can get direct access to their FTP site, from which you can download tick level data too.

http://www.histdata.com/

As the data is all in a simple CSV text format, it is easy to parse, however it is important to check which timezone the data is in. In this case the dates are in EST so will need to be converted accordingly.

### FXCM
The team at FXCM have helpfully uploaded a good selection of price candle and tick data to github.

* Tick Data - https://github.com/fxcm/FXCMTickData
* Price Candles - https://github.com/fxcm/FXCMTimeSeriesData


## PCF & PTF File Formats
I have created my own binary file formats for storing price data:

* **PCF Format** - One minute price ticks, one months worth per file.
* **PTF Format** - Individual price ticks, one days worth per file.

My main motivation for this was for speed of backtesting. Reading millions of price ticks from text files is not very efficient! I wanted to provide a way to store the data in a binary format that could be read and written as quickly as possible. The two formats I developed are very similar and use the same simple techniques to simultaneously compress them and make them faster to access.

The resulting files are actually very similar in size to the gzip compressed text file from which they are typically generated - however they are 10 times faster to access!

Why not use a database?

1. **Compression** - The data is huge taking up a lot of hard drive space. If storing in a database the data would not be compressed (as otherwise it would be pretty pointless using a database!)
2. **Simplicity** - You will often want to move the data between devices, potentially selecting specific instruments or time periods to copy, which is trivial with files.
3. **Access** - The data is only likely to ever be accessed by instrument and date. As the files are stored by instrument and named with the date of the data they contain, their is little advantage to a database.

It is obvious that a database still provides a wealth of useful data access and manipulation features, so I intend to provide JDBC tooling to persist tick and candle in the future.

### PCF Files

The **PCF** (Price Candle Format) file format is a custom binary format I created for storing price candles. It allows price candles to be read or written very quickly while resulting in files that are orders of magnitude smaller than your typical Excel CSV formatted text file.

Each file contains a months worth of 1 minute price candles sorted in time order. The filename will simply be the date of the contents of the file:

<blockquote>
For example: 2016-03-24.pcf
</blockquote>

When loading in PCF files, you use an instance of the [PcfFileManager](https://htmlpreview.github.io/?https://raw.githubusercontent.com/robindrew/robindrew-javadoc/master/docs/com/robindrew/trading/price/candle/format/pcf/source/file/PcfFileManager.html). This class handles locating and loading files from a single directory. It makes assumptions as to the directory structure:

1. The first level of sub-directories is the names of providers, e.g. **HISTDATA**
2. The second level of sub-directories is the names of instrument types, e.g. **CURRENCIES**
3. The third level of sub-directories is the names of individual instruments, e.g. **USDJPY**

<blockquote>
For example, if you wanted to gain access to price candles you stored in PCF files built from IG Index data for the forex pair GBPUSD, the directory structure the PcfFileManager would access would be:  

/IGINDEX/CURRENCIES/GBPUSD/*.pcf
</blockquote>

Because price candles stored in PCF files are split by month, it is a lot more efficient to access the files by asking for a date range (assuming you don't just want all available dates).

```java
// Create the file manager
IPcfSourceManager manager = new PcfFileManager(...);

// Get the source set for the instrument you are interested in
IInstrument instrument = Instruments.FTSE_100;
ITradeDataProvider provider = TradeDataProvider.IGINDEX;
IPcfSourceSet sourceSet = manager.getSourceSet(instrument, provider);

// Access only files in the date range you are interested in
LocalDateTime from = LocalDateTime.of(2016, 01, 01, 0, 0);
LocalDateTime to = LocalDateTime.of(2016, 03, 01, 23, 59);
Set<? extends IPcfSource> files = sourceSet.getSources(from, to);

// Create the stream source ready for processing
IPriceCandleStreamSource source = new PcfSourcesStreamSource(files);
```