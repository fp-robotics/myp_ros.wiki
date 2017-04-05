# ROS Messages
For a more comprehensive overview of ROS messages, see the [official ROS wiki entry on messages.](http://wiki.ros.org/msg) This tutorial just extracts the most essential information from this page to get you underway quickly.

### What is a ROS message?
ROS messages are simple data structures which contain information that is to be passed from one node to another. Each message is of a particular message type, which defines the type of information it stores. Message types are described in ROS's *.msg* format which is used to generate corresponding C++ headers and Python files at build-time to allow these messages to be used across either language.

A msg file has the following structure:
```
fieldtype1 fieldname1
fieldtype2 fieldname2
fieldtype3 fieldname3
```
Here, *fieldtype1* refers to the type of the object named *fieldname1* and can be either a built-in type or a the name of another ROS message. You can append a `[]` to the field name to indicate that object is an array of that type.

The available built-in types are:

|Primitive Type |Serialization |C++ |Python |
|---------------|--------------|----|-------|
|bool (1) |unsigned 8-bit int |`uint8_t` (2) |`bool` |
|int8 |signed 8-bit int |`int8_t` |`int` |
|uint8 |unsigned 8-bit int |`uint8_t` |`int` (3) |
|int16 |signed 16-bit int |`int16_t` |`int` |
|uint16 |unsigned 16-bit int |`uint16_t` |`int` |
|int32 |signed 32-bit int |`int32_t` |`int` |
|uint32 |unsigned 32-bit int |`uint32_t` |`int` |
|int64 |signed 64-bit int |`int64_t` |`long` |
|uint64 |unsigned 64-bit int |`uint64_t` |`long` |
|float32 |32-bit IEEE float |`float` |`float` |
|float64 |64-bit IEEE float |`double` |`float` |
|string |ascii string (4) |`std::string` |`str` |
|time |secs/nsecs unsigned 32-bit ints | [ros::Time](http://docs.ros.org/api/rostime/html/classros_1_1Time.html) | [rospy.Time](http://www.ros.org/doc/api/rospy/html/rospy.rostime.Time-class.html) | duration | secs/nsecs signed 32-bit ints |[ros::Duration](http://docs.ros.org/api/rostime/html/classros_1_1Duration.html) |[rospy.Duration](http://www.ros.org/doc/api/rospy/html/rospy.rostime.Duration-class.html) |


A good example is the **myp_ros/msg/SensorPacket.msg** file:
```
time            stamp
SensorData[]    sensors
uint32          length
```

Here we see there is a ROS time object named *stamp*, an array of SensorData messages named *sensors* and an unsigned 32-bit integer named *length*. The SensorData message is defined in **myp_ros/msg/SensorData.msg**. Since both these messages are part of the myp_ros package when we write SensorData ROS knows it is the message defined in myp_ros. If we wanted to use a message from another package, we would need to indicate which package we are getting the message from, for example `std_msgs/ColorRGB color`.

### Creating a Message
So now that we know how messages are structured, let's build one.

Create a directory in *myp\_ros\_tutorial* named *msg*. This is where all message files will be stored.

In that directory, create a file called *IntsAndText.msg* which contains the folowing:
```
int32 first
int32 second
int32 third
string text
```
Now we need to make sure the appropriate C++ headers and Python files are generated from this message description. Go into the CMakeLists.txt file once again and the line `message_generation` to the `find_package` call at the top of the CMakeLists.txt so that it looks like this:
```cmake
## Find catkin macros and libraries
## if COMPONENTS list like find_package(catkin REQUIRED COMPONENTS xyz)
## is used, also find other catkin packages
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  message_generation
)
```
Adding this line lets the compiler find the package needed to convert msg files into C++ and Python and add them to the path so that they can be used in your code.

Now find the following commented out lines:

```cmake
## Generate messages in the 'msg' folder
# add_message_files(
#   FILES
#   Message1.msg
#   Message2.msg
# )
```

We are going to remove the comments and enter our new message file name so that at build-time it the corresponding headers and files are generated. Replace these commented out lines with:

```cmake
# Generate messages in the 'msg' folder
add_message_files(
  FILES
  IntsAndText.msg
)
```
This changes tells the compiler which messages to find and build. 

Also replace the following commented lines:
```cmake
# Generate added messages and services with any dependencies listed here
# generate_messages(
#   DEPENDENCIES
#   std_msgs
# )
```
so that it looks like this:
```cmake
# Generate added messages and services with any dependencies listed here
 generate_messages(
   DEPENDENCIES
   std_msgs
)
```
This part calls the command to generate the messages.

One last change to this file needs to be to change this section:
```cmake
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES myp_ros_tutorial
#  CATKIN_DEPENDS roscpp rospy std_msgs
#  DEPENDS system_lib
)
```

so that the CATKIN_DEPENDS line is uncommented and followed by message_generation:

```cmake
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES myp_ros_tutorial
  CATKIN_DEPENDS message_runtime
#  DEPENDS system_lib
)
```

We also need to make a change in *package.xml* to reflect the new dependencies. Towards the end of the file, you will see some lines like this:
```xml
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>roscpp</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
  <run_depend>roscpp</run_depend>
  <run_depend>rospy</run_depend>
  <run_depend>std_msgs</run_depend>
```
All you need to do is add two tags, `<build_depend>message_generation</build_depend>` and `<run_depend>message_runtime</run_depend>` so that it looks like this:
```xml
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>roscpp</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
  <build_depend>message_generation</build_depend>
  <run_depend>message_runtime</run_depend>
  <run_depend>roscpp</run_depend>
  <run_depend>rospy</run_depend>
  <run_depend>std_msgs</run_depend>
```

Now simply rebuild your workspace and run `source ~/.bashrc`.

# ROS Topics
For a more comprehensive overview of ROS topics, see the [official ROS wiki entry on topics.](http://wiki.ros.org/Topics) This tutorial just extracts the most essential information from this page to get you underway quickly.

## What are ROS Topics?
ROS Topics are the mechanism used to pass messages between nodes. When a node wants to make information available to other nodes at run-time, it **publishes** messages to a **topic**. A topic is a unique string and is associated with a particular message type. Topics are created when a node creates a **publisher**, the topic is registered with the Master as well as its message type and the node which is publishing it. After that, other nodes may receive the messages published to this topic using a **subscriber**.

## Publishers and Subscribers
Publishers are classes provided by the ROS library which are used to **publish** messages to a **topic**. Subscribers are classes used to receive messages from topics. Once a subscriber subscribes to a particular topic, the Master manages a connection between the publishing node and the subscribing node, so that the information is passed directly between the two processes.

This means that when you **publish** messages to a topic that no node subscribes too, no information is actually being communicated, since no connections have been established. When a topic has multiple subscribers, both subscribers receive the same messages since at the same time since two individual connections are setup between the publisher and each subscriber.

## An Analogy
To use a quirky analogy, think of the Master as a big online shop which sells magazines. A new publisher (in both senses of the word) decides to start selling their weekly magazine on this online shop, so they advertise their magazine on the shop's website (they register a topic). 

Before anybody has subscribed to their magazine, no deliveries are being made (in the same way that no ROS messages are being communicated yet). After somebody subscribes, the online shop passes the subscriber's address to the magazine publisher and the publisher delivers the magazine directly to the subscriber (in the same way the Master manages a direct connection). Multiple magazine subscribers receive the same magazine at the same time since the publisher can make as many magazines as deliveries they need to make.

# Adding Publishers to Nodes
Now that we understand messages and topics, let's use them in our two nodes.

##### C++
The new adder node looks like this:
```cpp
#include <stdio.h>
#include <sstream>
#include "ros/ros.h"
#include "myp_ros_tutorial/IntsAndText.h"

// Main loop
int main(int argc, char **argv)
{
  // Initialize the node
  ros::init(argc, argv, "adder");
  ros::NodeHandle n;
  
  // Create a publisher
  ros:: Publisher pub = n.advertise<myp_ros_tutorial::IntsAndText>("addition", 100);
  
  // Create a rate
  ros::Rate rate(1); // 1 message per second

  // Declare variables
  int a, b, sum;

  // Load in values
  a = 1;
  b = 2;

  // Run our code in a loop until node is shutdown
  while (ros::ok())
  {
    // Compute sum
    sum = a + b;

    // Create string stream explaining result
    std::stringstream text;
    text << a << " + " << b << " = " << sum;
    
    // Create message
    myp_ros_tutorial::IntsAndText message;
    
    // Load in message components
    message.first = a;
    message.second = b;
    message.third = sum;
    message.text = text.str();
    
    // Publish the message
    pub.publish(message);
    
    // Sleep to fix loop rate
    rate.sleep();
  }
}
```
The publisher is created with the following line:

```cpp
  // Create a publisher
  ros:: Publisher pub = n.advertise<myp_ros_tutorial::IntsAndText>("addition", 100);
```
We give the name of the topic we want to publish to as the first argument and queue size as the second. The message type is passed as the template parameter. The queue size tells ROS how many old messages to keep if our code is trying to publish messages faster than the connection to the subscriber can handle.

We then also set up a rate so we can easily control how fast the messages are published:
```cpp
  // Create a rate
  ros::Rate rate(1); // 1 message per second
```

Next, we put the computation into a loop that will only exit when the node is killed:
```cpp
  // Run our code in a loop until node is shutdown
  while (ros::ok())
  {
```
The `rospy.is_shutdown()` function only returns true when a shutdown signal is sent to the node either via CTRL+C, some other process requesting the node to terminate (such as rosnode kill).

We also removed the print statement and instead stored this string as a variable we want to include in our message:
```cpp
    // Create string stream explaining result
    std::stringstream text;
    text << a << " + " << b << " = " << sum;
```
Then, we create an instance of the message, and assign the correct components to the message variables. We then publish this message through the publisher we created earlier:
```cpp
    // Create message
    myp_ros_tutorial::IntsAndText message;
    
    // Load in message components
    message.first = a;
    message.second = b;
    message.third = sum;
    message.text = text.str();
    
    // Publish the message
    pub.publish(message);
```
Finally, we call the Rate object's sleep function to sleep the appropriate ammount of time so that our while loop runs at 1Hz:
```cpp
    // Sleep to fix loop rate
    rate.sleep();
```


##### Python
The new subtractor node looks like this:
```python
#!/usr/bin/env python

import rospy
from myp_ros_tutorial.msg import IntsAndText

# Initialize the node
rospy.init_node('subtractor')

# Create Publisher
pub = rospy.Publisher('subtraction', IntsAndText)

# Create a rate
rate = rospy.Rate(1) # 1 message per second

# Initialize the variables
c = 3
d = 2

# Run our code in a loop until node is shutdown
while not rospy.is_shutdown():
    
    # Compute subtraction
    result = c - d

    # Create string explaining result
    text = str(c) + ' - ' + str(d) + ' = ' + str(result)

    # Load everything into the message
    message = IntsAndText(first=c, second=d, third=result, text=text)

    # Publish the result
    pub.publish(message)
    
    # Sleep to fix loop rate
    rate.sleep()

```

The publisher is created with the following line:

```python
# Create Publisher
pub = rospy.Publisher('subtraction', IntsAndText, queue_size=100)
```
We give the name of the topic we want to publish to as the first argument and the type of message as the second. The queue size tells ROS how many old messages to keep if our code is trying to publish messages faster than the connection to the subscriber can handle.

We then also set up a rate so we can easily control how fast the messages are published:
```python
# Create a rate
rate = rospy.Rate(1) # 1 message per second
```

Next, we put the computation into a loop that will only exit when the node is killed:
```python
# Run our code in a loop until node is shutdown
while not rospy.is_shutdown():
```
The `rospy.is_shutdown()` function only returns true when a shutdown signal is sent to the node either via CTRL+C, some other process requesting the node to terminate (such as rosnode kill).

We also removed the print statement and instead stored this string as a variable we want to include in our message:
```python
    # Create string explaining result
    text = str(c) + ' - ' + str(d) + ' = ' + str(result)
```
Then, we create the message, using keyword arguments to assign the correct message components and publish this message through the publisher we created earlier:
```python
    # Load everything into the message
    message = IntsAndText(first=c, second=d, third=result, text=text)

    # Publish the result
    pub.publish(message)
```
Finally, we call the Rate object's sleep function to sleep the appropriate ammount of time so that our while loop runs at 1Hz:
```python
    # Sleep to fix loop rate
    rate.sleep()
```

### Testing the Publishers
Rebuild your workspace to apply the changes to the C++ node.

Now run both your nodes in their own terminals, as well as a roscore. In a new terminal, type `rostopic list` and you should see both your "subtraction" and "addition" topics in the outputted list.

To see what messages are being published, enter `rostopic echo /addition` (again the slash allows for tab-completion). You will now see the messages being published on the topic.

# Adding Subscribers
Now we are going to add subscribers to each of our nodes. In the C++, we will subscribe to a new topic, named "a" which we will publish to from the command line. In the Python node, we will subscibe to the adder's "addition" topic, forming a connection between the two nodes.

