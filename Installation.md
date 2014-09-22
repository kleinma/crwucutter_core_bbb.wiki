#Installation of Ubuntu 14.04 and ROS Indigo on a BeagleBone Black#

##Install Ubuntu onto an SD Card##

1. Begin by downloading an [armhf port of Ubuntu Trusty (14.04)](https://rcn-ee.net/deb/microsd/trusty/bone-ubuntu-14.04-console-armhf-2014-08-13-2gb.img.xz).

2. After you have downloaded the .img.xz file, extract the image using a program such as [7zip](http://www.7-zip.org/). (Once 7zip is installed, right click on .img.xz file you just downloaded and click 7zip > Extract Here, to extract the .img file.)

3. Insert the micro SD card into your computer. Use [Win32 Disk Imager](http://sourceforge.net/projects/win32diskimager/files/latest/download) to write the image onto your micro SD card. (Select the .img file that you extracted in the previous step under "Image File". Select the drive of your micro SD card under "Device". Click "Write".)

4. Remove the micro SD card from your computer.

##Boot into Ubuntu on the BeagleBone Black##

1. After you've written the Ubuntu image to a micro SD card as described above, insert the micro SD card into the powered-off BeagleBone Black. Connect a mouse, keyboard, display, and Ethernet as needed.

2. Locate the "boot" button next to the micro SD card slot. It is labeled "S2" on Rev. C. While holding down this button, apply power to the board. Continue to hold the 'boot' button until the USER LEDs begin to flash. It is recommended that you use a 5V external power source. USB power may not be sufficient.

3. After about a minute your screen should show the login prompt. Sign in.
<p>User: ubuntu</p>
<p>Password: ubuntu</p>

4. You should now have Ubuntu terminal. Remember that any time you want to boot from micro SD you may have to hold down the 'boot' button. If you don't the BBB may just boot from whatever is on the eMMC.

##Flashing Ubuntu to the eMMC##

This process is an alternative to the previous two. With these instructions, instead of booting from the micro SD card, the image will be written to the local eMMC storage on the BeagleBone Black. At that point, the micro SD card is no longer needed.

1. Follow the instructions above, except download the version of [Ubuntu with the eMMC flasher](https://rcn-ee.net/deb/flasher/trusty/BBB-eMMC-flasher-ubuntu-14.04-console-armhf-2014-08-13-2gb.img.xz).

2. When booting the BeagleBone Black with this micro SD card, pause at the login screen for about 10 minutes. During this time the image will be flashed to the eMMC.

3. After about 10 minutes have passed the 4 LEDs should be solid and not flickering. Remove the power, remove the mirco SD, and then re-apply power to the board.

4. After about a minute your screen should show the login prompt. Sign in.
<p>User: ubuntu</p>
<p>Password: temppwd</p>

5. You should now have Ubuntu terminal. The micro SD card is no longer needed.

##Install ROS Indigo##

1. 