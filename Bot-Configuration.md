This tutorial was written from the perspective of a new user who is setting up EonBot for the first time. However, this section is useful for anyone with basic config questions. Strategy, Telegram and Remote Control configuration are all covered in their own sections of the wiki. Now let's get our bot up and running!

**NOTE: The settings you see in the screenshots below are my personal settings including strategies. These are not "official settings". Eonbot is a versatile tool that can be configured in any variety of ways that you choose.**

# SECTION: APP SETTINGS

**APP SETTINGS - FILES LOCATION:** Click on Path to Configs (under Files Location) and point it towards the configs folder. It is critical that we are pointing towards the correct folder.

**APP SETTINGS - OTHER SETTINGS:** This will populate info for the GUI's trading history and the API you enter here is for that purpose ONLY. This is not the api that will be used for trading and thus when creating this API on your exchange it just needs read only access.

**APP SETTINGS - SELECT EXCHANGE:** Select your exchange and add the associated API key and secret.

**APP SETTINGS - REFRESH INFO DELAY:** Select the interval that you want your GUI to refresh at. The lower the rate the more calls your API will make to your exchange. Please keep this in mind as some exchanges have limits on this. I have mine set to 300 (5 minutes).

NOTE: As of the writing of this wiki (02/18/18) Binance's api does not send trading history and thus this feature does not work with Binance. We expect a solution soon.

![](https://image.ibb.co/jCJQfx/GUI_APP_SETTINGS.jpg)

# SECTION: MAIN CONFIG EDITOR

MAIN CONFIG - EONBOT AUTHENTICATION: Enter your Eonbot username and password as provided by the developers when you purchased your license. Select your exchange.

MAIN CONFIG - EXCHANGE AUTHENTICATION: Enter your API's and Secret keys for your exchange account. Please remember that these API's must have permission to trade. Under API KEYS COUNT select the number of API's you choose. There is no limit. If you are trading over 10 currency pairs it is recommended to have 6 or more API's.

![](https://image.ibb.co/mzxbLx/MAIN_CONFIG_1.jpg)

MAIN CONFIG - STRATEGIES: This is a large and important topic that demands its own section. We will cover this more in-depth in the wiki.

![](https://image.ibb.co/hbvffx/main_config_2.jpg)

MAIN CONFIG - DCA (Dollar Cost Averaging aka Bag Buster): Another important topic with it's own wiki page.
https://github.com/officialeonbot/EonBot/wiki/DCA---Bag-Buster

![](https://image.ibb.co/jRSXtH/main_config_4.jpg)

MAIN CONFIG - OTHER SETTINGS: Again, the settings in the screenshot are my personal setup but all of this is up to you the user. Each setting has a description and is self-explanatory.

![](https://image.ibb.co/c3cUOH/main_config_9.jpg)

MAIN CONFIG - CURRENCY PAIRS: Select the currencies that you will be running on your exchange.

MAIN CONFIG - CURRENCY PAIRS - BTC TRADING LIMIT: Sets the amount of your exchange balance that you will use for trading. For example if you have .3 BTC in your exchange account and only want to allocate .1 of this to Eonbot trading then you would enter 0.1 into this section.

![](https://image.ibb.co/ifDYHc/main_config_5.jpg)

**SECTION: SUB CONFIGS EDITOR**

SUB CONFIGS - STRATEGIES: The use of subconfigs overrides the main configuration for a pair. 

![](https://image.ibb.co/b6dYHc/main_config_6.jpg)

SUB CONFIGS - DCA: The DCA settings for an individual pair. See the DCA explanation above.

![](https://image.ibb.co/kn9LVx/subconfig_other_setting.jpg)



