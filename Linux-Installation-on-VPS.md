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


















