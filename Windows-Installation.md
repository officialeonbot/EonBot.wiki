Follow the instructions below and you will be able to install EonBot on a Windows operating system. These instructions were prepared using Windows 10. I have also tested the bot on Windows Server 2012 and 2016 with success.

**Step 1**

Download the Eonbot GUI and executable files from the links below. 

Bot executable: https://www.dropbox.com/sh/3oa4l6gkdmg20jq/AACg6BGmCzMzOiNKPkSfGCwQa?dl=0

GUI: https://www.dropbox.com/sh/djylz04pg9s9ww4/AACxJ7K4BPXeHi2AqRdQwuRca?dl=0

Unzip the GUI folder and drag it to the folder where you will have you bot located. Personally, I just unzip the folder and drag it to my desktop.

Next, take the bot executable and move it to the configs folder located inside the gui folder. See the screenshot below.



While still in the Configs folder, right click and select "Open in Terminal".

Enter the following command in Terminal to make the bot executable. If you are using a newer version of the bot the name of the bot executable may be different than the example here and you need to use the name of the newer file.

chmod +x eonbot-v1.4.0-beta-1-linux-amd64

Now, close this Terminal window and navigate one step back to the main gui folder. Right click in this area and select "Open in Terminal". Enter the following command to make the gui executable. Do not close this Terminal window after entering in this command.

chmod +x EonbotDesktop-v1.4.0-beta-2-linux-x64

We are now ready to open the gui and begin configuring the bot. We are still in Terminal in the gui folder and will enter the following command.

./EonbotDesktop-v1.4.0-beta-2-linux-x64

Now we see the bot's gui open up. Exciting! Lets start configuring the bot. We will discuss required settings area by area. Also, please SAVE YOUR FILES by pressing the Save Settings button in the upper right hand corner of the gui any time you make a change or addition. For the remainder of this tutorial I will not provide this reminder to cut down on length. Please remember to save whenever you make changes on a page in the gui.

Step 5: Basic bot configuration
Section: APP SETTINGS
FILES LOCATION Click on Path to Configs (under Files Location) and point it towards the configs folder. It is critical that we are pointing towards the correct folder. See the screenshot below.


OTHER SETTINGS This will populate info for the GUI's trading history and the API you enter here is for that purpose ONLY. This is not the api that will be used for trading and thus when creating this API on your exchange it just needs read only access.
SELECT EXCHANGE: Select your exchange and add the associated API key and secret.

REFRESH INFO DELAY: Select the interval that you want your GUI to refresh at. The lower the rate the more calls your API will make to your exchange. Please keep this in mind as some exchanges have limits on this. I have mine set to 300 (5 minutes).

NOTE: As of the writing of this wiki (02/18/18) Binance's api does not send trading history and thus this feature does not work.

Section: MAIN CONFIG EDITOR
EONBOT AUTHENTICATION: Enter your Eonbot username and password as provided by the developers when you purchased your license. Select your exchange.

EXCHANGE AUTHENTICATION: Enter your API's and Secret keys for your exchange account. Please remember that these API's must have permission to trade. Under API KEYS COUNT select the number of API's you choose. There is no limit. If you are trading over 10 currency pairs it is recommended to have 6 or more API's.

At this point we want to test to make sure that the basic settings and API's are all valid and set correctly. We will run the bot executable in Terminal via the following command:

./eonbot-v1.4.0-beta-1-linux-amd64

The bot is now running! It will tell us "Currency pairs are empty". This is GOOD as we have not selected any yet. We are simply looking to make sure that the bot tells us that our license and API's are valid. CONGRATULATIONS! You have a working bot.

Now, lets shut down the bot and then you can begin the process of selecting currencies and strategies. Please review those sections of the wiki for further details.

For examples of properly set config files see this link: https://github.com/officialeonbot/EonBot/wiki/Example-Configuration-Files

Go back to the Configs file where the bot executable resides, right click inside the folder, open a Terminal window, and then enter the following command to end the bot.

killall -9 eonbot-v1.4.0-beta-1-linux-amd64

Once you have configured currencies and strategies go back to the Configs file where the bot executable resides, right click inside the folder, open a Terminal window, and then enter the following command to start the bot.

./eonbot-v1.4.0-beta-1-linux-amd64

Let's spend at least a short time and watch the info we see within Terminal. The bot is now running and able to make trades. Let's ensure that we see no errors and that all strategies look correct.

Step 6: Profit
Congratulations and I hope to see you in Lambo Land! Please reach out to us on Discord if you have any questions.