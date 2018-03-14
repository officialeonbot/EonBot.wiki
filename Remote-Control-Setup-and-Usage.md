One of the most exciting features of Eonbot is the ability to control your bot remotely!  There are many practical reasons why someone may want or need to do this. The most common scenario is someone who wants to have their bot running on a vps and then wants to control the bot remotely from their home pc. Since this is the most common scenario, this guide be be written from that viewpoint. However the process is the same regardless of where you want to use the bot from.

Now let's walk through the steps!

# Main Configuration Remote Setup
![](https://image.ibb.co/mUMDVH/GUI_RC_1.jpg)
1. Select **Configuration**.
2. Select **RC Settings** in the upper right hand corner of the GUI.
3. Enable the **GUI Remote Control**.
4. **Create a Username and Password** for your remote control. NOTE: This can be any combination of username and password that you choose and is not connected in any way to the Eonbot username/password in the Authentication settings. 
5. Under **GUI Remote Control Port** select the port on your remote computer/vps that your remote control will connect to. The port must be above 1024. If you are unfamiliar with ports you can read the following links below but there is no reason to overthink this. Select an unused port number above 1024 and you'll be set.
* https://www.tecmint.com/find-open-ports-in-linux/
* https://www.howtogeek.com/howto/28609/how-can-i-tell-what-is-listening-on-a-tcpip-port-in-windows/
6. **Save your settings** before you proceed to the next step.

**Note:** To ensure proper connection of the Remote Control to the bot make sure that if you have a firewall/anti-virus running on your machines (remote, home) that you have granted permissions so that the connection is not blocked. Currently when troubleshooting Remote Control issues for our users this has been the issue 100% of the time.

# File Check
1. Upon saving your settings you will now have a file in your **Configs folder** called **remote-config.json**.
2. This file should be in the configs folder where the bot will be located (vps, machine where bot is running, etc).
3. The bot should be running before you proceed to the next step.

# Remote Control Dashboard
![](https://image.ibb.co/cnAqAH/GUI_RC_2.jpg)
1. Open EonView on the machine you will be connecting FROM.
2. Select **Remote Control** from the left hand menu to access the **Remote Control Dashboard**.
3. Under Sever Address place the IP address of where your bot is running. If you are on a vps, your provider will have this address for you. If you need help locating the IP address use the links below to help you.
* https://www.wikihow.com/Check-the-IP-Address-in-Linux
* https://www.tp-link.com/il/faq-838.html 
4. Enter in the **port, username and password** you created for the Remote Control in the first section of this tutorial.
5. Press the Connect button in the upper right hand corner of EonView. 
6. We are now connected!  Check the pic below to see how this looks.

![](https://image.ibb.co/gvjHqH/Eon_View_RC_4.jpg)

# Using the Remote Control

There are many great ways to use your Remote Control!  Here are the current options.

1. Stop: Press this stop your bot.
2. Start: Press this to Start your bot.
3. Restart: Press this to perform a restart on the bot.
4. Download Files: You can download your config files in order to make changes.





