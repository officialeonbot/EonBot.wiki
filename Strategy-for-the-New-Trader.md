Hello everyone! One of the most frequent questions we're asked is: what is a profitable strategy that I can use?

The honest answer is that any of the bot's strategies can be profitable on the right coin. But when using a bot, and trying to understand how this all fits together, we understand that you need a place to start. Here are the settings that our Community Manager, DefVader, runs on his bot. We'll start with the settings themselves and then give you an example of their usage and finally, the logic behind WHY these settings are used.

# The Settings

Period: 3 mins (recommended 15 mins for new traders)

**Buy Strategy: SPARK**

* Spark Base Indicator: EMA (20 Period)

* Buying Price 1.75%

* Trends: ON

* Dynamic Price: OFF

**Sell Strategy: Basic**

* Minimum Profit Percentage: 0.85%

* Trends: ON


# Real Life Example
See the comments on the chart below. The bot buys VEN/BTC at 0.00039384 and then sells at 0.00041087 for a 4.3% gain.  Yes, a *4.3% gain* when the sell % was only set to 0.85%. This is the power of the trend watcher in action. It rode the price up and then sold on a reversal.

![](https://www.tradingview.com/x/Qgjas9tZ/)

Note: Ignore the NEO buy inbetween. ;)

![](https://image.ibb.co/nDUYyS/Screenshot_20180304_224511.jpg)



# The logic behind the settings

* Low-risk with moderate reward. Will typically net 1-2 trades per coin per day.

* Easy to plot out on a chart. Ease of charting means that it's also easy to modify settings. I modify my buy % daily, based on recent price action, but this takes me seconds to do. No staring at a chart for hours.

* Takes advantage of one of the best features the bot has to offer, the trend watcher, on both buys and sells. 

* Easy to stop/start when needed.

* Works on trading for any pair type - BTC, USDT, ETH, etc.


# FAQ

Q: How exactly do you chart this strategy?
A: 


Q: Why 15 minute periods for new traders?

A: A few reasons. 15 min periods perform well on backtesting. This is because they are just long enough to filter out many false breakouts and short enough to get in on positive price movement before the move is exhausted. This strategy can work on ANY timeframe but you will want to chart it before you feel comfortable. In the meantime, in order to be safe, I would recommend 15 min periods.

Q: What amount per trade would you recommend?

A: Whatever you're comfortable with. 10%-20$ of your total balance per trade is typical but I would use the minimum amount per trade possible until you feel comfortable.

Q: Can you combine DCA with this strategy?

A: Hopefully you don't need to but yes this is a perfect combination of strategies. You are already buying below the EMA and so it is unlikely you would need to move through more than 2-3 DCA levels before a profitable sale is made. Check out the DCA/Bag Buster section of the wiki for recommended settings.

Q: How would I modify this strategy to get more trades per day? Wouldn't I get more trades at 1% below EMA? 

A: Sure but then you also open yourself up to more risk and you'll need the sells to go consistently above 1.5% to really profit (on average) or your profit will be eaten up by fees. Personally I'd rather have 1-3 high-probability trades at higher buy amounts than 4-7 lower-probability trades. Look at the chart above as an example of this. If I had the buy set at 1% I would have likely ended up with a bag I would have had to DCA my way out of. Would I have been able to DCA into a profitable trade? Yes. But it would have taken longer to get to a profitable position. Patience is a virtue.
  

