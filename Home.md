Welcome to the SikTsum wiki!

# Overview
SikTsum is an auto sender tool for [LINE: ディズニー ツムツム](http://www.disney.co.jp/games/dtt.html), Disney Tsum Tsum Japan version only, scripted using [SikuliX](http://sikulix.com/).

It first start by claiming coins and hearts from mailbox one by one until end of list or no coins to be collected. It only click on the collect button with a small coin icon on the top right and ignore those without the icon. SikTsum then starts to send hearts on the leader board. It will stop sending and back to claim coins if end/top of list reach or after 60 times of page up/down of the leader board. The cycle then continue to repeat itself.   

# Tool Requirement
Any computer PC/Mac that can be delegated for collecting coins and sending hearts. SilTsum takes control of your mouse such that you can not use the computer while it is running. 

# Configuration  
Please get the following installed:
* Get [Java](http://www.java.com) if you haven't;
* Download and install [Sikuli 1.1.0 (SikuliX)](https://launchpad.net/sikuli/sikulix/1.1.0);
* Download [BlueStack 2](http://www.bluestacks.com). Please make sure you are installing BS2 while SikTsum does not work on BS1.

# BS and Tsum Setup
1. Have your email account ([instruction here](https://help.line.me/line/?contentId=20000059)) registered in [Line](http://line.me/) and no need to install Line in BS.
1. Run BS.
1. Install TsumTsum in BS.
1. Login Tsum Tsum with your registered email account.
1. BS window size must be 1344 X 756. You can either change the display resolution or just resize BS and locate it to the top left corner with BS sidebar hidden from the display.

# Running the tool
1. Double click on sikulix.jar in your SikuliX install path to bring up the IDE.
1. Open the SikuliX project [v0.2.1](https://github.com/chouwong/SikTsum/releases/tag/v0.2.1)
1. Click on the Run icon (Crtl+R) to run
1. Press Alt-Shift-c to stop

# Troubleshoot
* If SikTusm does not work for your, you should consider replacing the images come from the download. The best way to do so is to use the SikuliX IDE to cut all the images from screen, with about the same size as the original, then name the images same as the original. 