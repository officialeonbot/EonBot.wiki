# Introduction

One of the most exciting aspects of Eonbot is that, in Basic and Spark strategies, we have the option to compliment those strategies with a Trend Watcher! **The goal of this setting is to help you trade only once a trend has been confirmed.** 


**Trends, when combined with price action and the proper strategy, can result in buys BELOW the percentage you've set and sells ABOVE the profit margin percentage you've set. This makes the Trend Watcher a powerful trading tool.**


This tutorial will review how trends are determined and then how we will use them in our trading.


For confirmation of a trend the bot reviews the Exponential Moving Average (EMA) length you've set in your bot's configuration. 


When the EMA of the current candle is above the EMA of the previous candle an uptrend is confirmed.


When the EMA of the current candle is below the EMA of the previous candle a downtrend is confirmed. 


Let's go into detail and explore what this all means, including an actual example of how this works in live trading. 

</br>

# Things to Understand FIRST

**Before we start you will need to have a firm grasp of Basic and Spark strategies as well as the two types of moving averages that Eonbot uses.**

* Basic (https://github.com/officialeonbot/EonBot/wiki/Trading-Strategies---Basic)

* Spark (https://github.com/officialeonbot/EonBot/wiki/Trading-Strategies---Spark)

* Simple Moving Average: The simple moving average is calculated by adding up the closing prices of the last X number of periods and then dividing that number by that same number of periods thus creating an average.

* Exponential Moving Average: An EMA is similar to an SMA except it's calculation gives more weight to recent price action which makes it react faster to recent price changes.

# Settings

The Trend Watcher is based on your EMA setting in the bot's config. Here is where you set your EMA.

![](https://image.ibb.co/hPKs0H/Trend_Settings.jpg)

Here is an example of a valid strategy setup which utilizes trends.

![](https://image.ibb.co/fCm87x/Trend_Settings_2.jpg)

# Uptrend

Let's look at how an uptrend is calculated. We'll discuss how to use trends later on in this tutorial. For now, we need to understand how it is built first. Here is an example.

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

As we can see in the pic below the EMA price is higher than the SMA price. This is used as confirmation of an uptrend. The way to think about this is that the weighted average of the most recent price action is greater then the weighted average of the price action overall. 

![](https://image.ibb.co/e80jVH/Uptrend.jpg)

# Downtrend

Using the same coin example and setup above, we now see that the EMA of the current candle is lower than the EMA of the previous candle and thus a downtrend has been confirmed.

**SMA Price: .000095072**

**EMA Price: .000094676**

![](https://image.ibb.co/kC8zxx/Downtrend.jpg)

# Trade Example

This is a work in progress. I currently have a series of trades which are setup to provide specific examples of how this functions in live trading. Once the trades are complete I will upload the logs and pics showing the exact points the trades were made.

In the meantime here is a mock trade showing how this would work under the following conditions.

Coin: WABI

Candle period: 30 minutes

SMA: 20 period (blue line below with a band set at 1.2%, our buy price)

EMA: 5 period (yellow line below)

Buy Strategy: Spark at 1.2%

Sell Strategy: Basic at .90%

Trend Watcher: ON

Dynamic Price: OFF

The buy: The trend watcher sees an uptrending EMA (orange line) and the current price is just below our buy percentage of 1.2% (edge of the band). Both conditions are met therefore a buy is initiated.

The sell: The trend watcher sees a downtrending EMA and the current price is above our sell target of .9%. Both conditions are met and the bot initiates a sell. In this instance the bot would have sold at 1.2% above the buy price. I have personally had sells where the trend watcher sold at over 5% above buy price as the bot will ride the price up until a downtrend is confirmed.

![](https://image.ibb.co/iyvjVH/Trend_Buy_Sell_example.jpg)

# Trade examples in progress

The following trades are running on livestream for testing purposes and will be updated to the wiki once complete, including logs, so that you are able to see the full process from start to finish.

Spark Buy / Spark Sell / Trends = ICX

Spark Buy / Basic Sell / Trends = TRX

Basic Buy / Basic Sell / Trends = NEO

Basic Buy / Spark Sell / Trends = BNB


Spark Buy / Spark Sell / Trends + Dynamic = ETH

Spark Buy / Basic Sell / Trends + Dynamic = LTC

Basic Buy / Basic Sell / Trends + Dynamic = VEN

Basic Buy / Spark Sell / Trends + Dynamic = EOS


Spark Buy / Spark Sell / Dynamic = NANO

Spark Buy / Basic Sell / Dynamic = XEM

Basic Buy / Basic Sell / Dynamic = XLM

Basic Buy / Spark Sell / Dynamic = NCASH


