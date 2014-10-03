##Install the drivers##
Enter the `/src` directory in your catkin workspace and clone the following packages.

```
git clone https://github.com/ros/diagnostics.git
git clone https://github.com/ros-drivers/sicktoolbox.git
git clone https://github.com/ros-drivers/sicktoolbox_wrapper.git
```

Then `cd` to your workspace directory and build the packages.

```
catkin_make
```