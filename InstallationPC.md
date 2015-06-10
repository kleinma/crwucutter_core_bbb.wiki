#Installation of Ubuntu Trusty Tahr (14.04) and ROS Indigo Igloo on a PC#

##Using a Virtual Machine##

First download a copy of Ubuntu. I prefer Xubuntu (Ubuntu with the xfce desktop manager) because it is lighter weight, which can speed things up when you are using a virtual machine. Either find the version you want at the [download page](http://mirror.us.leaseweb.net/ubuntu-cdimage/xubuntu/releases/14.04/release/) or use these direct links to the [32 bit](http://mirror.us.leaseweb.net/ubuntu-cdimage/xubuntu/releases/14.04/release/xubuntu-14.04.2-desktop-i386.iso) or [64 bit](http://mirror.us.leaseweb.net/ubuntu-cdimage/xubuntu/releases/14.04/release/xubuntu-14.04.2-desktop-amd64.iso) versions (Careful, these are large files!).

Second, download VMWare Player (Windows) or VMWare Fusion (Mac) (available at the [Software Center](https://softwarecenter.case.edu/). Install this. When it prompts you for the location of the operating system installation file, point it to the `.iso` file that you downloaded in the previous step. There may be some more prompts to choose a user name, password, and computer name. They may also ask how many resources you want to devote to the virtual machine. The higher the better for your virtual machine, but, the worse for your actual OS.

Once Ubuntu is installed, and you are logged in, open up a terminal window. From here, follow the [ROS installation directions](http://wiki.ros.org/indigo/Installation/Ubuntu). Notes:
- You can typically skip step 1.1.
- Install the `ros-indigo-desktop-full` version.