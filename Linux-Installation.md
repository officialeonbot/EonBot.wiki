Follow the instructions below and you will be able to install EonBot on a Linux operating system (OS) based virtual private server (VPS). These instructions were prepared using Ubuntu 17.10 with MATE desktop but EonBot can be installed on any other Linux OS you prefer. Some installation steps (commands) could be different on other Linux OS's.

If you are installing on a dedicated system, and not a VPS, simply skip the first three steps.

**Minimum VPS System Requirements: Single core processor and 512mb of ram.**

# **Step 1: Connect to your VPS via SSH**
For the purposes of this tutorial I will assume you are connecting from a Windows pc. I recommend that you use WinSCP (https://winscp.net/eng/index.php) as it has PuTTY integration, allows you access to the VPS, uploads FTP files and edit files.

Your VPS provider will have given you access information such as your IP Address, username and password. We will now setup a new connection. Enter your IP address into the Host Name field. Enter your port number in port number field. Your username is typically “root” and the root password is the one your VPS provider assigned to you. See the example screen below.

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/login.png?v=2373)

Now open a Terminal connection by clicking the command window/terminal icon. This is the icon to the right of Synchronize in the picture below.  

![](https://objects-us-west-1.dream.io/kbimages/images/24_WinSCP.png)

# **Step 2: Update your VPS**

I recommend that you update your system before proceeding. You do this by entering this command in terminal: 
**_apt-get update_**  

Install all recommended packages. 

Next we will uninstall unzip which we will use later to unzip or bot files. Execute the following command in Terminal:
_**sudo apt-get install unzip**_

# **Step 3: Connect to your VPS via VNC**

Let's now switch from Terminal to your Linux VPS desktop. Your VPS should have specific instructions on how to connect to your desktop via VNC. Login to your desktop via the username/password assigned by your VPS provider. Typical username is _**root**_ and then an assigned password.

I use VNC Viewer for Chrome on my Windows home system. It is an addon for Chrome and is simple to install and use. 

https://www.realvnc.com/en/connect/download/vnc/

https://chrome.google.com/webstore/detail/vnc%C2%AE-viewer-for-google-ch/iabmpiboiopbgfabjmgeedhcmjenhbla?hl=en

# **Step 4: Download and setup the bot file structure**

Once you are logged into the desktop, we will download the bot files. Ubuntu has Firefox browser installed by default. Lets open Firefox and navigate to the following links where we will download the bot executable and GUI.

Bot executable: https://www.dropbox.com/sh/3oa4l6gkdmg20jq/AACg6BGmCzMzOiNKPkSfGCwQa?dl=0

GUI: https://www.dropbox.com/sh/djylz04pg9s9ww4/AACxJ7K4BPXeHi2AqRdQwuRca?dl=0

Unzip the gui folder and drag it to the folder where you will have you bot located. Personally, I just unzip the folder and drag it to my desktop. 

Next, take the bot executable and move it to the _**configs**_ folder located inside the gui folder. See the screenshot below.

![](https://image.ibb.co/mE8j0n/config_exe_example.jpg)

While still in the Configs folder, right click and select "Open in Terminal".

Enter the following command in Terminal to make the bot executable. If you are using a newer version of the bot the name of the bot executable may be different than the example here and you need to use the name of the newer file.

**_chmod +x eonbot-v1.4.0-beta-1-linux-amd64_**

Now, close this Terminal window and navigate one step back to the main gui folder. Right click in this area and select "Open in Terminal". Enter the following command to make the gui executable. Do not close this Terminal window after entering in this command.

**_chmod +x EonbotDesktop-v1.4.0-beta-2-linux-x64_**

We are now ready to open the gui and begin configuring the bot. We are still in Terminal in the gui folder and will enter the following command.

**_./EonbotDesktop-v1.4.0-beta-2-linux-x64_**

Now we see the bot's gui open up. Exciting! Lets start configuring the bot. We will discuss required settings area by area. Also, please SAVE YOUR FILES by pressing the Save Settings button in the upper right hand corner of the gui any time you make a change or addition. For the remainder of this tutorial I will not provide this reminder to cut down on length. **Please remember to save whenever you make changes on a page in the gui.**

# **Step 5: Basic bot configuration**

**NOTE: The settings you see in the screenshots below are my personal settings including strategies. These are not "official settings". Eonbot is a versatile tool that can be configured in any variety of ways that you choose.**

**SECTION: APP SETTINGS**

APP SETTINGS - FILES LOCATION Click on Path to Configs (under Files Location) and point it towards the configs folder. It is critical that we are pointing towards the correct folder.

APP SETTINGS - OTHER SETTINGS This will populate info for the GUI's trading history and the API you enter here is for that purpose ONLY. This is not the api that will be used for trading and thus when creating this API on your exchange it just needs read only access.

APP SETTINGS - SELECT EXCHANGE: Select your exchange and add the associated API key and secret.

APP SETTINGS - REFRESH INFO DELAY: Select the interval that you want your GUI to refresh at. The lower the rate the more calls your API will make to your exchange. Please keep this in mind as some exchanges have limits on this. I have mine set to 300 (5 minutes).

NOTE: As of the writing of this wiki (02/18/18) Binance's api does not send trading history and thus this feature does not work with Binance. We expect a solution soon.

![](https://image.ibb.co/hTeMD7/config_folder_example.jpg)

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
For examples of properly set config files see this link: https://github.com/officialeonbot/EonBot/wiki/Example-Configuration-Files

Go back to the Configs file where the bot executable resides, right click inside the folder, open a Terminal window, and then enter the following command to end the bot.

_**killall -9 eonbot-v1.4.0-beta-1-linux-amd64**_

Once you have configured currencies and strategies go back to the Configs file where the bot executable resides, right click inside the folder, open a Terminal window, and then enter the following command to start the bot.

_**./eonbot-v1.4.0-beta-1-linux-amd64**_

Let's spend at least a short time and watch the info we see within Terminal. The bot is now running and able to make trades. Let's ensure that we see no errors and that all strategies look correct.

# **Step 6: Profit**

Congratulations and I hope to see you in Lambo Land! Please reach out to us on Discord if you have any questions.



















