# ROS Messages
For a more comprehensive overview of ROS messages, see the [official ROS wiki entry on messages.](http://wiki.ros.org/msg) This tutorial just extracts the most essential information from this page to get you udnerway quickly.

### What is a ROS message?
ROS messages are simple data structures which contain information that is to be passed from one node to another. Each message is of a particular message type, which defines the type of information it stores. Message types are described in ROS's *.msg* format which is used to generate corresponding C++ headers and Python files at build-time to allow these messages to be used across either language.

A msg file has the following structure:
```
fieldtype1 fieldname1
fieldtype2 fieldname2
fieldtype3 fieldname3
```
Here, *fieldtype1* refers to the type of the object named *fieldname1* and can be either a built-in type or a the name of another ROS message. You can append a ´[]´ to the field name to indicate that object is an array of that type.

The available built-in types are:



A good example is the myp_ros/msg/SensorPacket.msg file:
´´´
time stamp
SensorData[] sensors
uint32 length
´´´