#Project 0: An Intro to ROS#
In this short project we will take a quick look at the two biggest players in ROS: **nodes** and **topics**. We will write two nodes (i.e. programs) which will run simultaneously. One node will publish **messages** to a **topic** (think of a topic as a mailbox that only allows a specific type of mail and a message as one piece of that mail) and the other node will subscribe to messages published on that topic. This is the way in which nodes pass information to one another.

The cool thing is that the subscriber doesn't care who is talking to it and the publisher doesn't care who it's talking to. All they care about is getting the message out or reading the message.

An example of this on a robot is a navigation node (`nav_node.cpp`) and a map creation node (`map_creation_node1.cpp`). The navigation node subscribes to a topic (the special mailbox) where only "map" objects can be placed. It knows it needs a "map" object, because its algorithm looks at the map and then decides where to go.

Now let's consider the map creation node. Supposed this node just reads a hard coded file on the computer, bundles that information up as a "map" object, and then publishes that "map" message to the topic that the navigation node is subscribing to. Now the navigation node has something to read! Now this is where things get interesting. Say, someone decides to write another node `map_creation_node2.cpp`. Instead of just reading from a file on the computer, this node gets information from cameras and LIDAR and creates a map on the fly. It bundles this map up into a "map" message and publishes it to the same topic as `map_creation_node1.cpp`. So now, we can close down our first publisher node, run our new publisher node, and the navigation node begins navigating with the new map without making any changes. In fact, it doesn't even know a new node is publishing those messages!

It's this ability to easily create modular, massively distributed systems that makes ROS so powerful and useful for robotics.

So, onto our first project.

##Step 1:##