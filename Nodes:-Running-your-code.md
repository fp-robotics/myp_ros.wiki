We will now learn how to run your C++ or Python code under ROS by using _nodes_.

# Contents
* [Running Code Through ROS](#running)
* [Using Nodes](#using)

<a name="running"></a>
# Running Code Through ROS
### Storing and Compiling
##### C++
Let's say that you have a simple C++ program that adds two integers and prints the result:
```cpp
#include <stdio.h>

// Main loop
int main(int argc, char **argv)
{
  // Declare variables
  int a, b, sum;

  // Load in values
  a = 1;
  b = 2;

  // Compute sum
  sum = a + b;

  // Print result
  printf("%d + %d = %d\n", a, b, sum);
}
```

As a very first step, all we will do is learn how to compile this code with catkin and run it using ROS.

To start with, let's put this code somewhere. If you have followed the previous tutorial and created a *myp_ros_tutorial* package, there should already be an automatically generated directory named _src_ inside *myp_ros_tutorial* directory. This is where we place all the source code for C++ executables. Go ahead and copy the above code snippet into a file named _adder.cpp_ inside *~/catkin_ws/src/myp_ros_tutorial/src*.

Now to tell catkin we would like it to compile this code with each call of *catkin build*. Find the automatically generated *CMakeLists.txt* file inside the *myp_ros_tutroial* package directory. About three quarters down the file you should see some commented out lines of code which provide a template for adding C++ executables:

```cmake
## Declare a C++ executable
# add_executable(myp_ros_tutorial_node src/myp_ros_tutorial_node.cpp)

## Add cmake target dependencies of the executable
## same as for the library above
# add_dependencies(myp_ros_tutorial_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

## Specify libraries to link a library or executable target against
# target_link_libraries(myp_ros_tutorial_node
#   ${catkin_LIBRARIES}
# )
``` 

We will use this template to compile *adder.cpp*. Copy the following lines of code underneath the above comments:
```cmake
# Declare a C++ executable
add_executable(adder src/adder.cpp)

# Add cmake target dependencies of the executable
# same as for the library above
add_dependencies(adder ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

# Specify libraries to link a library or executable target against
target_link_libraries(adder
  ${catkin_LIBRARIES}
)
```
Now your *adder.cpp* will be compiled at the next call of `catkin build` from within the workspace. Let's do that now:
```sh
cd ~/catkin_ws
catkin build
source devel/setup.bash
```
Notice the `source devel/setup.bash` at the end. Remember from the previous chapter that we added such a line to our *.bashrc* so that we would always have our executable code available to ROS. The *.bashrc* is only called when a new shell is opened. Since we have just performed a new build, to make sure everything is made available in our current shell, we manually source the *setup.bash*.

Sourcing the *setup.bash* will be important shortly, when we run the code, however before we do, let's also get a python script in our workspace.

##### Python
Python does not require compilation however you should still organize your code appropriately. It is standard ROS practice to place Python files in a directory inside the package named _scripts_. Some ROS users choose to distinguish between Python files which are intended to be run as executables by having a seperate _nodes_ directory, however for this tutorial we will simply place all our Python code in the _scripts_ folder.

Create the _scripts_ directory in ~/catkin_ws/src/myp_ros_tutorials/ and place inside the following code into a file named *subtractor.py*:

```python
#!/usr/bin/env python

c = 3
d = 2

result = c - d

print(str(c) + ' - ' + str(d) + ' = ' + str(result))
```
Make sure to also make the script executable using the following command:
```sh
roscd myp_ros_tutorial/scripts
chmod +x subtractor.py
```
### Running
With your C++ code compiled and your Python script executable, you would normally run your code by typing in the path to that file. The Python file is simply in the *scripts* directory and catkin places your C++ executable in `~/catkin_ws/devel/lib/myp_ros_tutorial`. Therefore you would normally run each of them with the following commands, respectively:
```sh
~/catkin_ws/devel/lib/myp_ros_tutorial/adder
```
```sh
~/catkin_ws/src/myp_ros_tutorial/scripts/subtractor.py
```

To do this more easily however we will use ROS's command line tool *rosrun*. The syntax is:
```sh
rosrun <package_name> <executable>
```
Just like *roscd*, *rosrun* supports tab completion. Try running both the commands below using tab completion to more easily locate the files:
```sh
rosrun myp_ros_tutorial adder
```
```sh
rosrun myp_ros_tutorial subtractor
```

It is worth noting here that we haven't actually used any of the ROS libraries yet. Here we are simply demonstrating an easy way to run your code when it is organized into packages. Once we start using the ROS library correctly in our code however, running such an executable will create what is called a _node_.

So now it's time to turn these bits of code into proper ROS Nodes, so that we can start using the benefits of ROS.

<a name="using"></a>
# Using Nodes
As mentioned above, whilst we have now placed our code into our catkin workspace and can run them using rosrun, we have yet to actually utilize ROS at runtime. To do this, we must add some simple commands so that when we run them, they do so under the ROS framework. Then, before we run them, we start the main ROS process, *roscore* which facilitates all ROS's functionalites.

### roscore
The __roscore__ process is a necessary background process for the running of any ROS node. If you try and start a node before this process has begun it will simply wait until you start a __roscore__ before it does anything.

Running __roscore__ generates a _ROS Master_ process to organize all communication between nodes as well as ROS Logging process to organize logging. To run a __roscore__ simply open a terminal and enter:
```sh
roscore
```

If you receive any errors, please check your network configuration [using this guide.](http://wiki.ros.org/ROS/NetworkSetup).

### Creating Nodes
##### C++
To make our C++ program run as a node, we only need to add three new lines:
```cpp
#include <stdio.h>
#include "ros/ros.h"

// Main loop
int main(int argc, char **argv)
{
  // Initialize the node
  ros::init(argc, argv, "adder");
  ros::NodeHandle n;

  // Declare variables
  int a, b, sum;

  // Load in values
  a = 1;
  b = 2;

  // Compute sum
  sum = a + b;

  // Print result
  printf("%d + %d = %d\n", a, b, sum);
}
```
The first of the two additions, `#include "ros/ros.h"`, is merely to import the standard ROS library.

The second and third additions are the important one:
```cpp
ros::init(argc, argv, "adder");
ros::NodeHandle n;
```
Here, the node is given a name with the call to `ros::init` and then initialized with this name with the creation of the NodeHandle. At this point it looks for a ROS Master and registers itself as a new node to the system.

To apply these changes to the executable, rebuild your code now.

##### Python
To make our Python program run as a node, we add two very similar lines:
```python
#!/usr/bin/env python

import rospy

# Initialize the node
rospy.init_node('subtractor')

# Initialize the variables
c = 3
d = 2

# Compute subtraction
result = c - d

# Print result
print(str(c) + ' - ' + str(d) + ' = ' + str(result))
```
Just as above `import rospy` is simply to import the standard ROS Python module.

Again, the importance is in the second addition:
```python
rospy.init_node('subtractor')
```
Once again, we look for a ROS Master and let it know of our name.

To test these nodes, first make sure you have a roscore process running in a terminal. Then run `rosrun myp_ros_tutorial adder` in one terminal and `rosrun myp_ros_tutorial subtractor.py` in another. They should run exactly as before these modifications as long as there is a roscore running.

You can also shutdown your roscore and try running the nodes again. You will see they will output a message indicating no master was found and that they are waiting for one. Then, once you start a roscore process, they will find it themselves, register and run as normal.

### Spinning
When you run each of these nodes, they exit immediately after printing their results. Often we want nodes to stay active until we decide they should shutdown. 

In both C++ and Python ROS provides a "spin" function which prevents the code from exiting whilst still being able to perform callback tasks and without taking too much CPU in an idle state. We will now add `ros::spin()` and `rospy.spin()` to the ends of our nodes so that they stay active until we decide to shut them down.

##### C++
To make our C++ program run as a node, we only need to add three new lines:
```cpp
#include <stdio.h>
#include "ros/ros.h"

// Main loop
int main(int argc, char **argv)
{
  // Initialize the node
  ros::init(argc, argv, "adder");
  ros::NodeHandle n;

  // Declare variables
  int a, b, sum;

  // Load in values
  a = 1;
  b = 2;

  // Compute sum
  sum = a + b;

  // Print result
  printf("%d + %d = %d\n", a, b, sum);

  // Spin to avoid exiting
  ros::spin();
}
```

##### Python
```python
#!/usr/bin/env python

import rospy

# Initialize the node
rospy.init_node('subtractor')

# Initialize the variables
c = 3
d = 2

# Compute subtraction
result = c - d

# Print result
print(str(c) + ' - ' + str(d) + ' = ' + str(result))

# Spin to avoid exiting
rospy.spin()
```
Rebuild your code to update the C++ node.

### Managing Nodes
Once again, run each of these nodes in their own terminal, make sure you also have a master running (it can be the same one from before if you haven't shut it down yet). Now open a new terminal and enter `rosnode list`. You will see both the "adder" and "subtractor" nodes listed as well as "rosout" which is the logging node automatically created by the Master.

**rosnode** is a command line tool that lets you get information about the nodes running in your distributed system as well as shut them down. Try shutting down the subtractor node with `rosnode kill subtractor`. If you check the terminal in which this node was running, the process should have stopped along with giving some information on the shutdown.

Any name in ROS, for example "adder", can also be used with a forward slash before it. When using a forward slash at the beginning of a name, ROS command line tools provide tab-completion functionality, so you can interact quicker. Try shutting down the "adder" node using rosnode and tab-completion with `rosnode kill /adder`.
___
[Previous Tutorial <<< Catkin: Organizing and building your code](https://github.com/fp-robotics/myp_ros/wiki/Catkin:-Organizing-and-building-your-code)  
[Next Tutorial >>> Messages and Topics: Communicating between nodes](https://github.com/fp-robotics/myp_ros/wiki/Messages-and-Topics:-Communicating-between-nodes)