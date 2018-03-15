## Introduction
I actually started to investigate trading in 2009. I started my first job at an investment bank in IT the year before only to find myself watching with disbelief as the financial system collapsed. I was one of the lucky ones, working on a Bond trading system that was actually kept by Commerzbank when my bank, Dresdner Kleinwort, was acquired by them. However it was numbing to see whole banks of desks suddenly vacated overnight. Over the course of a few months, half the floor I was working on was empty.

But through all this I was constantly bombarded by financial news from the TV screens set up all around the office. In particular one thing I noticed was that some index called the Dow Jones Industrial Average was dropping like a stone. With all the uncertainty for our jobs, I started wondering if there was actually money to be made by such violent shifts in the stock market. I rather halfheartedly started investigating the world of spread betting and how it can be utilized to make money on falling stocks as well as rising ones.

But the time was not right for me. Of the many things I read, I realised that to actually make money through trading you needed not only a solid trading strategy, but a significant amount of initial funds with which to trade. One thing I did not have! I dabbled a little with trades on the FTSE 100, but ended up losing as much money as I made. I just didn't have the time to invest, to be there to respond to price movements as they happened. In addition, being a software developer, I wanted to write automated software to make my life easier. But there was no API access to these systems, so I gave up and moved on...

Over a year ago now though my interest was briefly kindled in the wake of the Brexit announcement. I wondered what would be happening in the markets in response and when I noticed the pound dropping against the dollar I started looking at what was new in the world of spread betting. I quickly discovered that several companies were offering API access to their trading systems and my interest grew...

## Technical Analysis
Each trader has their own approach to trading. For me it was always going to be heavily biased towards technical analysis. As a software developer I knew from the outset I would want to be able to automate my trading to the greatest degree possible. But minimal interaction with the trades would mean I needed to come up with a system based on charting alone. So I dusted off the few books I bought on Technical Analysis all those years ago, and looked for techniques that I could use and appealed to me personally.

### The Triangle Pattern
The one the jumped out at me relatively quickly and has been a bit of an obsession ever since, was the triangle pattern. With a demo account on IG index, I would browse through recent price history at multiple time scales and look for the various patterns. The one I kept finding time and again was the triangle, where prices fluctuate in an ever decreasing range until they suddenly break out. Whether they break high or low, you just run with it and attempt to make money from the sudden price movement.

I have been able to make money fairly consistently on this particular pattern and have used it as the basis for my first automated trading strategy. From looking at the chart below, you can see there are two main hurdles to overcome to identify a triangle. Firstly you need to be able identify the key high and low pivot points on the chart. Then you need to be able to draw a best fit line through the highs and lows respectively and identify if they are forming a triangle. 

[[https://github.com/robindrew/robindrew-trading/blob/master/src/main/resources/images/chart01.gif]]

Importantly there must be at least three highs and three lows defining the triangle to be sure it is firmly established. A more weakly established triangle can still be traded, but the risk increases accordingly. In this particular example the pivot points defining the triangle are very well established when break out finally occurs.



