It is recommended that when setting up your Linux vps that you create a non-root user for security. Securing your capital is of the utmost importance and if you operate your bot in root (With Administrator privileges) then you are risking the following:

* When you're logged as root = all applications are running with root privileges meaning every vulnerability in Firefox, Flash, OpenOffice, etc, can now destroy your system because possible viruses now have access everywhere.
* You don't really need to be logged in as root. If you need to run several commands as root and you are annoyed by having to enter your password several times when sudo has expired all you need to do is sudo -i and you are now root. Want to run some commands using pipes? Then use sudo sh -c "command1 | command2". 
* And many more...

SO how do we setup a non-root user? The commands can be a bit different depending on your OS. Our Linux tutorial used Ubuntu as the OS and so our tutorial here will as well. If you are using a different Linux distro then simply Google how to create a non-root user for that OS.  Now let's begin.

1. Open a Terminal in Desktop or access via ssh if running a headless distro.
2. Enter the following command: _**su -**_
3. Enter your root password.
4. When you are logged in as root, the command prompt should end with # instead of $.
5. Enter the following command and replace _newuser_ with the username you've selected: **_adduser newuser_**
6. Enter your chosen password and confirm it.
7. You will be asked to enter information for the user account you just created. This is entirely optional. I have personally never entered info here. Simply press enter through these steps.
8. Finally, you'll be asked to confirm that the information you provided was correct. Enter _**Y**_ to continue.
9. Enter the following command: _**exit**_
10. You are now logged out of root entirely.
11. Re-access your system and now login as the user account you created.

