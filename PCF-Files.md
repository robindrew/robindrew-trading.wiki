The **PCF** (Price Candle Format) file format is a custom binary format I invented for storing price candles. It allows price candles to be read or written very quickly while resulting in files that are orders of magnitude smaller than your typical Excel CSV formatted text file.

Each file contains a months worth of 1 minute price candles sorted in time order. The filename will simply be the date of the contents of the file:

<blockquote>
For example: 2016-03-24.pcf
</blockquote>

When loading in PCF files, you use an instance of the [PcfFileManager](https://htmlpreview.github.io/?https://raw.githubusercontent.com/robindrew/robindrew-javadoc/docs/master/com/robindrew/trading/price/candle/format/pcf/source/file/PcfFileManager.html). This class handles locating and loading files from a single directory. It makes assumptions as to the directory structure:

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