Follow the instructions below and you will be able to install EonBot on a Linux operating system (OS) based virtual private server (VPS). These instructions were prepared using Ubuntu 17.10 Desktop OS but EonBot can be installed on any other Linux OS you prefer. Some installation steps (commands) could be different on other Linux OS's.

**Minimum System Requirements: Single core processor and 512mb of ram.**

# **Step 1: Connect to your VPS**
For the purposes of this tutorial I will assume you are connecting from a Windows pc. I recommend that you use WinSCP (https://winscp.net/eng/index.php) as it has PuTTY integration, allows you access to the VPS, uploads FTP files and edit files.

Your VPS provider will have given you access information such as your IP Address, username and password. We will now setup a new connection. Enter your IP address into the Host Name field. Enter your port number in port number field. Your username is typically “root” and the root password is the one your VPS provider assigned to you. See the example screen below.

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/login.png?v=2373)

Now open a Terminal connection by clicking the command window/terminal icon. This is the icon to the right of Synchronize in the picture below.  

![](https://objects-us-west-1.dream.io/kbimages/images/24_WinSCP.png)

I recommend that you update your system before proceeding. You do this by entering this command in terminal: 
**_apt-get update_**  

Install all recommended packages. 

Next we will uninstall unzip which we will use later to unzip or bot files. Execute the following command in Terminal:
_**sudo apt-get install unzip**_


Let's now switch from Terminal to your Linux VPS desktop. Your VPS should have specific instructions on how to connect to your desktop via VNC. Login to your desktop via the username/password assigned by your VPS provider. Typical username is _**root**_ and then an assigned password.

I use VNC Viewer for Chrome on my Windows home system. It is an addon for Chrome and is simple to install and use. 

https://www.realvnc.com/en/connect/download/vnc/

https://chrome.google.com/webstore/detail/vnc%C2%AE-viewer-for-google-ch/iabmpiboiopbgfabjmgeedhcmjenhbla?hl=en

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

Now we see the bot's gui open up. Exciting! Lets start configuring the bot.

The first thing we see is **App Settings**. These are the settings for the gui itself and trading history. The next step is CRITICAL. Let's click on Path to Configs (under Files Location) and point it towards the configs folder. See the screenshot below.

![](https://image.ibb.co/hTeMD7/config_folder_example.jpg)

As always, SAVE YOUR FILES by pressing the Save Settings button in the upper right hand corner of the gui. For the remainder of this tutorial I will not provide this reminder to cut down on length. Please remember to save whenever you make changes on a page in the gui.




















