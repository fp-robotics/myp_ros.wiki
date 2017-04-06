# Provided Actions
* /move_joint_action
  * Moves the joints to a particular reference position array
* /move_tool_action
  * Moves the tool to a particular reference pose.

# Using Actions
To send action goals through a GUI interface use the following command:
```bash
rosrun actionlib axclient.py move_joint_action myp_ros/MoveToJointReferenceAction
```

NOTE: You will need to have wx installed, you can do so with 
```bash
sudo apt-get install python-wxgtk3.0*`.
```

To use actions from a node, please look at the following examples:
##### Python
* Using a [node](https://github.com/fp-robotics/myp_ros/blob/master/scripts/actions_example.py) which directly sends goals to the actions in two different ways.
* Using a [node sending joint goals](https://github.com/fp-robotics/myp_ros/blob/master/scripts/move_joint_action_node.py) and a [node sending tool goals](https://github.com/fp-robotics/myp_ros/blob/master/scripts/move_tool_action_node.py) each making use of our [QueuingClient class](https://github.com/fp-robotics/myp_ros/blob/master/scripts/myp_actions.py) to create a goal queue.


___
[Previous Tutorial <<< Services: Giving simple commands to the PRob](https://github.com/fp-robotics/myp_ros/wiki/Services:-Giving-simple-commands-to-the-PRob)  
[Next Tutorial >>> Plotting: Using rqt_plot to plot information in real time](https://github.com/fp-robotics/myp_ros/wiki/Plotting:-Using-rqt_plot-to-plot-information-in-real-time)