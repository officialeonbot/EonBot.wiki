Follow the instructions below and you will be able to install EonBot on a Linux operating system (OS) based virtual private server (VPS). These instructions were prepared using Ubuntu 16.04 Desktop OS but EonBot can be installed on any other Linux OS you prefer. Some installation steps (commands) could be different on other Linux OS's.

**Minimum System Requirements: Single core processor and 512mb of ram.**

# **Step 1: Connect to your VPS**
For the purposes of this tutorial I will assume you are connecting from a Windows pc. I recommend that you use WinSCP (https://winscp.net/eng/index.php) as it has PuTTY integration, allows you access to the VPS, uploads FTP files and edit files.

Your VPS provider will have given you access information such as your IP Address, username and password. We will now setup a new connection. Enter your IP address into the Host Name field. Enter your port number in port number field. Your username is typically “root” and the root password is the one your VPS provider assigned to you. See the example screen below.

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/login.png?v=2373)

Now open a Terminal connection by clicking the command window/terminal icon. This is the icon to the right of Synchronize in the picture below.  

![](https://objects-us-west-1.dream.io/kbimages/images/24_WinSCP.png)

I recommend that you update your system before proceeding. You do this by entering this command in terminal: 
**_apt-get update_**  Install all recommended packages. 

I prefer downloading the bot to my local machine, editing the config files (main and subconfigs) and then upload everything to the VPS once complete and for the purposes of this tutorial this is what we will do. 

**Configuration settings as well as strategies are discussed in other sections of the wiki. 

Go now to https://github.com/officialeonbot/EonBot/wiki/Bot-Configuration---Initial-Setup

We will work on doing basic configuration of the bot. Once complete we will head back to this page in order to complete the installation.** 

If you are comfortable with Linux, you can certainly download and unzip the bot directly to your system.

We will now create a folder for our bot via the following series of commands:
*_** cd ..**_
_*** cd /var/opt**_
_*** mkdir eon**_
_*** cd eon**_









