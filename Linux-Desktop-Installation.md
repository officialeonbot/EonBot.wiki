Follow the instructions below and you will be able to install EonBot on a Linux operating system (OS) based virtual private server (VPS). These instructions were prepared using Ubuntu 16.04 Desktop OS but EonBot can be installed on any other Linux OS you prefer. Some installation steps (commands) could be different on other Linux OS's.

# **Minimum System Requirements: Single core processor and 512mb of ram.**

# **Step 1: Connect to your VPS**
For the purposes of this tutorial I will assume you are connecting from a Windows pc. I recommend that you use WinSCP (https://winscp.net/eng/index.php) as it has PuTTY integration, allows you access to the VPS, uploads FTP files and edit files.

Your VPS provider will have given you access information such as your IP Address, username and password. We will now setup a new connection. Enter your IP address into the Host Name field. Enter your port number in port number field. Your username is typically “root” and the root password is the one your VPS provider assigned to you. See the example screen below.

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/login.png?v=2373)

Now open a Terminal connection by clicking the command window/terminal icon. This is the icon to the right of Synchronize in the picture below.




I recommend that you update your system before proceeding. You do this by entering this command in terminal: apt-get update

Install all recommended packages. Now, lets also inst
It is not required but it is recommended to run EonBot with non-root user for your VPS and your bot safety. Let’s create a new user with any username you wish. For this example I will call mine eonuser. Enter this command in terminal: adduser eonuser

Repeat password to confirm and press ENTER. It is not necessary to add any information about a new user so just press ENTER 5 times. To confirm new user creation enter letter Y and press ENTER.

Now let’s connect via VNC to your Linux desktop. Most VPS providers have instructions on how to do this. Some VPS providers also have prefered or even required VNC that need to be used on their servers. Please check with your VPS provider. Also, here are a few resources to assist:
http://ubuntuhandbook.org/index.php/2016/07/remote-access-ubuntu-16-04/
https://www.tightvnc.com/doc/win/TightVNC_for_Windows-Installation_and_Getting_Started.pdf




