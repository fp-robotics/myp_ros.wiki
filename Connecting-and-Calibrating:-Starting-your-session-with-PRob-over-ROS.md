# Network Setup
The first thing you need to do is set up your machine to communicate over a network with PRob. In this setup you have two options, the first is editing the /etc/hosts file, the second is exporting environment variables.

The first option requires root privileges, but is a simpler solution, so we only recommend the second solution if you do not have root privileges, or expect your IP to change often.

### Editing /etc/hosts
Open the /etc/hosts file on your machine with root privileges using nano (or any other text editor of choice):
```bash
sudo nano /etc/hosts
```

Add the following two lines:



# Starting a ROS MyP Session
At startup, PRob provides a single service called "connect". This service allows you to setup your connection to the robot, initiating all services and actions which allow you to control the robot over ROS.

If you have already established a connection through the MyP browser interface, upon calling the "connect" service, you will be prompted with a dialog box asking if you would like to close the browser based connection.

To connect and calibrate the robot from the command line, run:
```bash
rosservice call /connect real PRob2R normal
```

You may also pass 'skip' instead of 'normal' to skip calibration, however you will not be able to move the robot without calibration.

To terminate the connection to the robot from the command line, run:

```bash
rosservice call /connect disconnect _ _
```
The underscores can be any string, since when the first argument passed is "disconnect" the service ignores the following two arguments.

The arguments to this service are summarized in the table below:

| Argument Name | Argument Type | Argument Options |
| ------------- | ------------- | ---------------- |
| robot_kind    | string        | 'real', 'disconnect' |
| model         | string        | 'PRob2R'         |
| calibration   | string        | 'normal', 'skip' |

To establish and terminate a connection from within a node, use the following snippets:

##### C++
```cpp
#include "ros/ros.h"
#include "myp_ros/ConnectionCommand.h"
#include <cstdlib>
#include <string>

int main(int argc, char **argv)
{
    // Initialize the ROS node
    ros::init(argc, argv, "connecting_node");  
  
    // Create our node handle
    ros::NodeHandle n;

    // Instantiate a service object for the Connect service
    // NOTE: all values are defaulted to empty strings
    myp_ros::ConnectionCommand connect_srv; 

    // Load in the request values
    mj_srv.request.robot_kind = "real";
    mj_srv.request.model = "PRob2R";
    mj_srv.request.calibration = "normal";

    // Wait till the service is online
    ros::service::waitForService("connect", -1);

    // Directly call the service
    if (ros::service::call("connect", connect_srv))
    {
        // If the request was successfully sent and a response was received print the response
        printf("%s\n", connect.response.message.c_str());
    }
    else
    {
        ROS_ERROR("Failed to call service connect");
        return 1;
    }

    // Now to disconnect

    // Load in the request values
    mj_srv.request.robot_kind = "disconnect";


    // Directly call the service
    if (ros::service::call("connect", connect_srv))
    {
        // If the request was successfully sent and a response was received print the response
        printf("%s\n", connect.response.message.c_str());
    }
    else
    {
        ROS_ERROR("Failed to call service connect");
        return 1;
    }

```

##### Pythin
```python
import rospy
from myp_ros.srv import ConnectionCommand

'''
Wait for the connection service to be provided by the PRob.
Connect to the PRob using this service.
Print out the response.
'''
rospy.wait_for_service('connect')
connect = rospy.ServiceProxy('connect', ConnectionCommand)
resp = connect('real', 'PRob2R', 'normal')
rospy.loginfo(resp.message)

# Now to disconnect
resp = connect('disconnect', '', '')
``` 

---
[Next Tutorial >>> Topics: Receiving information from PRob](https://github.com/fp-robotics/myp_ros/wiki/Topics:-Receiving-information-from-PRob)