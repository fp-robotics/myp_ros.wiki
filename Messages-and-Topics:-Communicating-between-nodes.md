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




# ROS Topics
For a more comprehensive overview of ROS topics, see the [official ROS wiki entry on topics.](http://wiki.ros.org/Topics) This tutorial just extracts the most essential information from this page to get you udnerway quickly.

##
ROS Topics are the mechanism used to pass messages between nodes. When a node wants to make information available to other nodes at run-time, it **publishes** messages to a **topic**. A topic is a unique string