# Welcome to the MyP ROS Wiki!
# Contents
* [New to ROS?](#new)
* [Installing myp_ros](#install)
* [Using myp_ros](#using)

<a name="new"></a>
## New to ROS?
If you are completely new to ROS, catkin and/or gazebo, do not worry! The PRob is a great tool to start learning ROS and these beginner tutorials will get you underway in no time:

1. [Installation: Getting ROS on your machine](https://github.com/fp-robotics/myp_ros/wiki/Installation:-Getting-ROS-on-your-machine)
2. [Introduction: The concept behind ROS](https://github.com/fp-robotics/myp_ros/wiki/Introduction:-The-Concept-behind-ROS)
3. [Catkin: Organizing and building your code](https://github.com/fp-robotics/myp_ros/wiki/Catkin:-Organizing-and-building-your-code)
4. [Nodes: Running your code](https://github.com/fp-robotics/myp_ros/wiki/Nodes:-Running-your-code)
5. [Messages and Topics: Communicating between nodes](https://github.com/fp-robotics/myp_ros/wiki/Messages-and-Topics:-Communicating-between-nodes)

[//]: # (6. Services: Calling functions between nodes)
[//]: # (7. Actions: Performing tasks over time)
[//]: # (8. Parameters: System-wide variables)
[//]: # (9. Launch: Organizing run-time)
[//]: # (10. Networking: Distributing across multiple machines)


<a name="install"></a>
## Installing myp_ros
Setting up your machine to communicate with your PRob over ROS is a quick and easy process. If you have not installed ROS or set up a catkin workspace please see the [Installation](https://github.com/fp-robotics/myp_ros/wiki/Installation:-Getting-ROS-on-your-machine) and [Catkin](https://github.com/fp-robotics/myp_ros/wiki/Catkin:-Organizing-and-building-your-code) beginner tutorials above.

### No Pre-existing Catkin Workspace
To install the myp_ros package in a new catkin workspace, run the following commands:
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
git clone https://github.com/fp-robotics/myp_ros.git
cd ..
catkin build # or catkin_make depending on which build command you prefer
echo "source ~/catkin_ws/devel/bash.setup" >> ~/.bashrc
source ~/.bashrc
```

### Pre-existing Catkin Workspace
To install the myp_ros package in a pre-existing catkin workspace, run the following commands:
```
cd ~/catkin_ws/src
git clone https://github.com/fp-robotics/myp_ros.git
cd ..
catkin build # or catkin_make depending on which build command you prefer
source devel/bash.setup
```

If your catkin workspace is a different directory, replace `~/catkin_ws/src` with `/path/to/your/workspace/src`

<a name="using"></a>
## Using myp_ros
Once you are familiar with ROS and setup to go, these intermediate tutorials will take you through the various ways you can use your PRob with ROS as well as how to contribute the new exciting things you develop to the online community:

1. [Connecting and Calibrating: Starting your session with PRob over ROS](https://github.com/fp-robotics/myp_ros/wiki/Connecting-and-Calibrating:-Starting-your-session-with-PRob-over-ROS)
2. [Topics: Receiving information from PRob](https://github.com/fp-robotics/myp_ros/wiki/Topics:-Receiving-information-from-PRob)
3. [Services: Giving simple commands to the PRob](https://github.com/fp-robotics/myp_ros/wiki/Services:-Giving-simple-commands-to-the-PRob)
4. [Actions: Giving advanced commands to the PRob](https://github.com/fp-robotics/myp_ros/wiki/Actions:-Giving-advanced-commands-to-the-PRob)
5. [Plotting: Using rqt_plot to plot information in real-time](https://github.com/fp-robotics/myp_ros/wiki/Plotting:-Using-rqt_plot-to-plot-information-in-real-time)

[//]: # (6. Simulator: Using Gazebo to simulate the PRob)
[//]: # (7. Contribution: Adding to the online community)