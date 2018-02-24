Follow the instructions below and you will be able to install EonBot on a Windows operating system. These instructions were prepared using Windows 10. I have also tested the bot on Windows Server 2012 and 2016 with success. Now let's get started!


# **Step 1: Download EonBot**

Download the Eonbot GUI and executable files from the links below.

Bot executable: https://www.dropbox.com/sh/3oa4l6gkdmg20jq/AACg6BGmCzMzOiNKPkSfGCwQa?dl=0

GUI: https://www.dropbox.com/sh/djylz04pg9s9ww4/AACxJ7K4BPXeHi2AqRdQwuRca?dl=0

For the purpose of this tutorial I will just move the downloaded gui folder and executable to my desktop for ease of use.

Let's unzip the gui folder (EonbotDesktop-v1.4.0-beta-2-win32-x64) and drag the unzipped folder to the desktop. Then, move the executable (EonbotDesktop-v1.4.0-beta-2.exe) inside the configs folder which is inside the gui folder. This step is critical. See the screenshot below to make sure you have your executable located in the proper folder as seen here.

![](https://image.ibb.co/fv0Ssc/Untitled_2.jpg)

# **Step 2: Open theGUI **

Now lets return to the main GUI folder and open the GUI application (EonbotDesktop-v1.4.0-beta-2).

Now we see the bot's gui open up. Exciting! Lets start configuring the bot. We will discuss required settings area by area. Also, please SAVE YOUR FILES by pressing the Save Settings button in the upper right hand corner of the gui any time you make a change or addition. For the remainder of this tutorial I will not provide this reminder to cut down on length. 

**When making changes to config files via the GUI do not navigate to the next page without saving on your current page. This is critical and helps ensure that files are not duplicated and/or formatted accordingly.**

**Step 3: Bot Configuration**

**NOTE: The settings you see in the screenshots below are my personal settings including strategies. These are not "official settings". Eonbot is a versatile tool that can be configured in any variety of ways that you choose.**

**SECTION: APP SETTINGS**

APP SETTINGS - FILES LOCATION Click on Path to Configs (under Files Location) and point it towards the configs folder. It is critical that we are pointing towards the correct folder.

APP SETTINGS - OTHER SETTINGS This will populate info for the GUI's trading history and the API you enter here is for that purpose ONLY. This is not the api that will be used for trading and thus when creating this API on your exchange it just needs read only access.

APP SETTINGS - SELECT EXCHANGE: Select your exchange and add the associated API key and secret.

APP SETTINGS - REFRESH INFO DELAY: Select the interval that you want your GUI to refresh at. The lower the rate the more calls your API will make to your exchange. Please keep this in mind as some exchanges have limits on this. I have mine set to 300 (5 minutes).

NOTE: As of the writing of this wiki (02/18/18) Binance's api does not send trading history and thus this feature does not work with Binance. We expect a solution soon.

![](https://image.ibb.co/jCJQfx/GUI_APP_SETTINGS.jpg)

**SECTION: MAIN CONFIG EDITOR**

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

**REMOTE CONTROL (RC SETTINGS)**

This will also have it's own section in the wiki. I highly recommend the use of Telegram so that you are able to monitor and make changes when you are mobile.

![](https://image.ibb.co/doGTHc/main_config_7.jpg)

# Now you are ready to start the bot!

Let's return back to our Configs folder where our executable and subconfig folders are located.

![](https://image.ibb.co/doGTHc/main_config_7.jpg)

Hold down the SHIFT key and then right click inside the folder. Inside the menu, select **Open command window here**.

![](https://preview.ibb.co/caLcAx/how_to_start_cmd_example.jpg)

Enter the exact name of your executable into the command window. If your Windows system is using Power Shell you will enter ./ prior to the executable name. For clarification here is an example...

Command window: eonbot-v1.4.0-beta-3-windows-amd64.exe

Power Shell: ./eonbot-v1.4.0-beta-3-windows-amd64.exe

![](https://image.ibb.co/mWxhAx/cmd_window_example.jpg)

# **Step 4: Profit!**

Take a quick moment, at the very least, to review the data you see in the command window and confirm there are no issues. 

Thank you for reading and we'll see you in Lambo Land!