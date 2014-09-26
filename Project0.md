#Project 0: An Intro to ROS#
In this short project we will take a quick look at the two biggest players in ROS: **nodes** and **topics**. We will write two nodes (i.e. programs) which will run simultaneously. One node will publish **messages** to a **topic** (think of a topic as a mailbox that only allows a specific type of mail and a message as one piece of that mail) and the other node will subscribe to messages published on that topic. This is the way in which nodes pass information to one another.

The cool thing is that the subscriber doesn't care who is talking to it and the publisher doesn't care who it's talking to. All they care about is getting the message out or reading the message.

An example of this on a robot is a navigation node, `nav_node.cpp`, and a map creation node, `map_creation_node1.cpp`. `nav_node.cpp` subscribes to a topic (the special mailbox) where only "map" messages can be placed. It needs a "map" message, because its algorithm looks at a map in order to decide where to go.

Now let's consider `map_creation_node1.cpp`. Suppose this node just reads a hard coded file that we put on the computer. This file contains all the information that we would want to put in a map. It then bundles that information up as a "map" message, and then publishes that "map" message to the topic that `nav_node.cpp` is subscribing to. Now the navigation node has something to read!

Now this is where things get interesting. Say, someone decides to write another node `map_creation_node2.cpp`. Instead of just reading from a file on the computer, this node gets information from cameras and LIDAR and creates a map on the fly! It formats this map as a "map" message and publishes it to the same topic as `map_creation_node1.cpp`. So now, we can close down `map_creation_node1.cpp`, run `map_creation_node2.cpp`, and the `nav_node.cpp` begins navigating with the new map without us making any chances to its code. In fact, it doesn't even know a new node is publishing those messages!

It's this ability to easily create modular, massively distributed systems that makes ROS so powerful and useful for robotics. And that's why we're going to learn how to use it!

So, onto our first project.

###Step 1: Create a Workspace###

A workspace is a folder that is organized in a standard way. It has code (`.cpp` and `.py` files) and files that help compile and build your code. Create a directory called `ros_workspace/src` in your home directory `~/`, navigate to that folder using `cd`, and initialize the folder as your workspace using `catkin_init_workspace`.

```
mkdir -p ~/ros_workspace/src
cd ~/ros_workspace/src
catkin_init_workspace
```

You know have a `CMakeLists.txt` file located in `~/ros_workspace/src`. This file gives the command `catkin_make` the instruction for compiling and building your code, even though you don't have any yet. So, let's try it out!

```
cd ~/ros_workspace/
catkin_make
```

Now we have a `~/ros_workspace/devel` folder that contains a `setup.bash` file. Sourcing this file will overlay this workspace on top of your environment. To understand more about this see the general catkin documentation: [catkin](http://wiki.ros.org/catkin).

```
source ~/ros_workspace/devel/setup.bash
```

If you plan on always working in this workspace, add this line to `~/.bashrc`. You can just open up your favorite text editor and add the line to the end of the document. This will make sure that this happens every time you open a terminal (command line). Otherwise you must type it every time.

```
nano ~/.bashrc
```

###Step 2: Creating a Package###
ROS bundles bits of code and other important files that have a similar purpose into things called **packages**. From ROS's webpage:

> Software in ROS is organized in packages. A package might contain ROS nodes, a ROS-independent library, a dataset, configuration files, a third-party piece of software, or anything else that logically constitutes a useful module. The goal of these packages it to provide this useful functionality in an easy-to-consume manner so that software can be easily reused. In general, ROS packages follow a "Goldilocks" principle: enough functionality to be useful, but not too much that the package is heavyweight and difficult to use from other software.