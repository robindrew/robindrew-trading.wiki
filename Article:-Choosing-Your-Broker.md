There are a lot of brokers that provide API trading these days, but what is the difference between them and are there any that you should avoid? This guide is written purely from my own personal experience and is not even close to comprehensive. I suggest you consider it nothing more than an interesting place to start.

## IG Index
I will start with IG Index as it is the broker I am most familiar with. Overall I think I was lucky to choose this broker as a starting point as the quality of its web application and API are particularly high.

### Charts
Of the brokers I have sampled so far, I found the web charting provided by IG to be particularly good. The charts are clean and well presented, very slick to zoom in and out of and apply any number of indicators etc.

### Shares
A lot of brokers will provide only the major FX pairs, indices and commodities. For day trading, these are almost certainly the best to focus on, so this by no means an issue. The main reason I will be keeping my IG account, even if I decide to trade primarily on another broker, is for the huge number of shares you can trade through IG.

> Occasionally you are likely to spot some news about a company which you feel is a great trading opportunity. For example, the recent issues surrounding Facebook has provided a lot of volatility in the stock.

### API
The API access is the most well documented and comprehensive I have used, with documentation of all the REST calls and a companion so you can actually test the API calls before you even start writing a line of code.

* [REST API](https://labs.ig.com/rest-trading-api-reference)
* [REST Companion](https://labs.ig.com/sample-apps/api-companion/index.html)

## FXCM
The second broker I integrated with was FXCM. I am slightly wary of the company given that its former parent company, Global Brokerage, Inc. filed for bankruptcy at the end of 2017. However it is now effectively owned by Leucadia National which also owns the Jefferies Investment Bank.

### Micro Lots
FXCM provides trading at a much finer-grained level than most of its competitors. Most brokers provide trading in sizes closely equivalent to mini lots, however FXCM provide access in micro lots.

* Standard Lot = 100,000 units of base currency
* Mini Lot = 10,000 units of base currency
* Micro Lot = 1,000 units of base currency

As spread betting takes place primarily in pips, a micro lot can be said to be (very) approximately equivalent to 0.07 pips. Although the price and spread you achieve are the most important aspects of any trade you place, such small lot sizes are useful in allowing you to stagger your entry to or exit from a trade more smoothly.

> For example when trading EUR/USD, on IG Index the minimum £/point is 0.5 (50p), on FXCM the minimum £/point is 0.07 (7p)

### API
The API does not feel as mature as its rivals, however a number of github projects exist to help get you started. I found them particularly responsive to feedback about the APIs as well.

* [FXCM Github](https://github.com/FXCM)
