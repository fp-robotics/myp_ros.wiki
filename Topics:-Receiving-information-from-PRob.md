# Published Topics
PRob publishes the following topics:
* /current
  * myp\_ros/Current
  * The currents in the motors
* /digital\_inputs
  * myp\_ros/DigitalInputs
  * The read values from the digital inputs of the robot.
* /digital\_outputs
  * myp\_ros/DigitalInputs
  * The set values from the digital outputs of the robot.
* /joint\_angles
  * sensor\_msgs/JointState
  * The position, velocity and torques of the joints.
* /pose
  * geometry\_msgs/PoseStamped
  * The current pose of the robot end effector in meters with orientation as a quaternion
* /posture
  * myp\_ros/Posture
  * The current pose of the robot end effector in milimeters with orientation as roll, pitch, yaw
* /sensor\_packet
  * myp\_ros/SensorPacket
  * All the current sensors and their values

The actions provided by PRob will also publish the below topics, which will be discussed in the actions sections of these tutorials.
* /move\_joint\_action/cancel
* /move\_joint\_action/feedback
* /move\_joint\_action/goal
* /move\_joint\_action/result
* /move\_joint\_action/status
* /move\_tool\_action/cancel
* /move\_tool\_action/feedback
* /move\_tool\_action/goal
* /move\_tool\_action/result
* /move\_tool\_action/status

# Subscribing
For this section we will use the "/current" topic as an example, however you may interchange this topic with any other topic, making sure to also use the corresponding message type when needed.

To see the output of a topic in the command line, run:
```bash
rostopic echo /current
```

To subscribe to a topic from within a node, use the following snippets as a template:

##### C++
```
#include <stdio.h>
#include "ros/ros.h"
#include "myp_ros/Current.h"

/**
 * Callback function which is called everytime a message is published
 * on the "current" topic. That message is passed as the argument "msg"
 */
void current_callback(const std_msgs::Int32::ConstPtr& msg)
{
  // Print out using ROS_INFO so that the print also gets logged
  ROS_INFO("Current at joint 1 is: %f", msg->data[0]);
}

// Main loop
int main(int argc, char **argv)
{
  // Initialize the node
  ros::init(argc, argv, "current_subscriber");
  ros::NodeHandle n;
  
  // Create a subscriber
  ros::Subscriber sub = n.subscribe("current", 100, current_callback);

  // Spin to avoid exiting
  ros::spin();
}
```

##### Python
```python
#!/usr/bin/env python

import rospy
from myp_ros.msg import Current

def current_callback(msg):
    rospy.loginfo("Current at joint 1 is " + str(msg.data[0]))


# Initialize the node
rospy.init_node('current_subsciber')

# Create a Subscriber
sub = rospy.Subscriber('current', Current, current_callback, queue_size=100)

# Spin to avoid exiting
rospy.spin()
```

___
[Previous Tutorial <<< Connecting and Calibrating: Starting your session with PRob over ROS](https://github.com/fp-robotics/myp_ros/wiki/Connecting-and-Calibrating:-Starting-your-session-with-PRob-over-ROS)  
[Next Tutorial >>> Services: Giving simple commands to the PRob](https://github.com/fp-robotics/myp_ros/wiki/Services:-Giving-simple-commands-to-the-PRob)