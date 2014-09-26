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

Now we have a `~/ros_workspace/devel` folder that contains a `setup.bash` file. Sourcing this file will overlay this workspace on top of your environment. In other words, this script allows ROS to find the packages that are contained in your workspace. Don’t forget this process will have to be done on every new terminal instance! To understand more about this see the general catkin documentation: [catkin](http://wiki.ros.org/catkin).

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

Navigate to the `src` folder in your workspace and use `catkin_create_pkg` to create a package called `minimal_nodes` along with the necessary dependencies. We'll use `roscpp` and `std_msgs` in this example.

```
cd ~/ros_workspace/src
catkin_create_pkg minimal_nodes roscpp std_msgs
```

###Step 3: Write a Publisher Node###

```
#include <ros/ros.h>
#include <std_msgs/Float64.h>
int main(int argc, char **argv)
{
ros::init(argc,argv,"minimal_publisher1"); // name of this node will be "minimal_publisher1"
ros::NodeHandle n; // two lines to create a publisher object that can talk to ROS
ros::Publisher my_publisher_object = n.advertise<std_msgs::Float64>("topic1",1);
//"topic1" is the name of the topic to which we will publish
// the "1" argument says to use a buffer size of 1; could make larger, if expect network backups
std_msgs::Float64 input_float; //create a variable of type "Float64", which can be found by: roscd std_msgs
// and looking at the message type defined there.
// any message published on a ROS topic must have a pre-defined format, so subscribers know how to
// interpret the serialized data transmission
ros::Rate naptime(1); //create a ros object from the ros “Rate” class; set the sleep timer for 1Hz repetition rate
input_float.data=0.0;
while(ros::ok()) // do work here in infinite loop (desired for this example), but terminate if detect ROS has faulted
 {
 // this loop has not sleep timer, and thus it will consume excessive CPU time
 // expect one core to be 100% dedicated to this small task
 input_float.data = input_float.data+0.001; //increment by 0.001 each iteration
 my_publisher_object.publish(input_float); // publish the value--of type Float64-- to the topic "topic1"
 //next line will cause the loop to sleep for the balance of the desired period to achieve the specified loop frequency
 naptime.sleep();
 }
}
```

###Step 4: Write a Subscriber Node###

```
#include<ros/ros.h>
#include<std_msgs/Float64.h>
void myCallback(const std_msgs::Float64& message_holder)
{
 // the real work is done in this callback function
 // it wakes up every time a new message is published on "topic1"
 // Since this function is prompted by a message event, it does not consume CPU time polling for new data
 // the ROS_INFO() function is like a printf() function, except
 // it publishes its output to the default rosout topic, which prevents
 // slowing down this function for display calls, and it makes the
 // data available for viewing and logging purposes
 ROS_INFO("received value is: %f",message_holder.data);
 //really could do something interesting here with the received data…but all we do is print it
}
int main(int argc, char **argv)
{
 ros::init(argc,argv,"minimal_subscriber"); //name this node
 // when this compiled code is run, ROS will recognize it as a node called "minimal_subscriber"
 ros::NodeHandle n; // need this to establish communications with our new node
 //create a Subscriber object and have it subscribe to the topic "topic1"
 // the function "myCallback" will wake up whenever a new message is published to topic1
 // the real work is done inside the callback function
 ros::Subscriber my_subscriber_object= n.subscribe("topic1",1,myCallback);
 ros::spin(); //this is essentially a "while(1)" statement, except it
 // forces refreshing wakeups upon new data arrival
 // main program essentially hangs here, but it must stay alive to keep the callback function alive
 return 0; // should never get here, unless roscore dies
}
```

###Step 5. Create a Launch File###

```
<launch> 
 <node name= "minimal_publisher" pkg= "minimal_nodes" type= "minimal_publisher" /> 
 <node name= "minimal_subscriber" pkg= "minimal_nodes" type= "minimal_subscriber" /> 
</launch>
```

Other guides to ROS are here and [here](http://www.cse.sc.edu/~jokane/agitr/agitr-letter.pdf).