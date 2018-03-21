# Introduction

One of the most exciting aspects of Eonbot is that, in Basic and Spark strategies, we have the option to compliment those strategies with a Trend Watcher! **The goal of this setting is to help you trade only once a trend has been confirmed.** 

For confirmation of a trend the bot reviews the Exponential Moving Average (EMA) length you've set in your bot's configuration. 

When the EMA of the current candle is above the EMA of the previous candle an uptrend is confirmed.

When the EMA of the current candle is below the EMA of the previous candle a downtrend is confirmed. 

Let's go into detail and explore what this all means, including an actual example of how this worked in a live trade. 

# Things to Understand FIRST

**Before we start you will need to have a firm grasp of Basic and Spark strategies as well as the two types of moving averages that Eonbot uses.**

* Basic (https://github.com/officialeonbot/EonBot/wiki/Trading-Strategies---Basic)

* Spark (https://github.com/officialeonbot/EonBot/wiki/Trading-Strategies---Spark)

* Simple Moving Average: The simple moving average is calculated by adding up the closing prices of the last X number of periods and then dividing that number by that same number of periods thus creating an average.

* Exponential Moving Average: An EMA is similar to an SMA except it's calculation gives more weight to recent price action which makes it react faster to recent price changes.

# Uptrend

Here's an example of an uptrend as it happened. Here was the setup of my bot at the time of the uptrend.

Coin: WABI

Candle period: 30 minutes

SMA: 20 period

EMA: 5 period

Buy Strategy: Spark at 1.2%

Sell Strategy: Basic at .90%

Trend Watcher: ON

Dynamic Price: OFF

Current price: .00009628

**SMA Price: .0000942205**

* Blue line in the pic below.

**EMA Price: .0000957608**

* Orange line in the pic below.

As we can see in the pic below the EMA price is higher than the SMA price. This is used as confirmation of an uptrend.

![](https://image.ibb.co/e80jVH/Uptrend.jpg)

# Downtrend





