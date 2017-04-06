# Provided Services
PRob provides the following services once connected:

* /close_gripper
* /connect
* /get_sensors
* /move_joint
* /move_linear_axis
* /move_to_pose
* /move_tool
* /open_gripper
* /play_path
* /play_tool_pvt
* /read_gripper_angle
* /read_tcp_pose
* /recognize_object
* /release_mode
* /remove_sensor
* /rosout/get_loggers
* /rosout/set_logger_level
* /run_simple_path
* /say
* /send_sensor_instruction
* /wait
* /wait_for_motor
* /write_digital_outputs
* /zero_joints

To see the service type of one of these services use the command:
```bash
rosservice info /move_joint
```

To see the arguments and return values of the corresponding message type, use:
```bash
rossrv show myp_ros/MoveJoint
```

# Calling a Service
To call a service from the command line type `rosservice call /move_joint` then press tab in order to get a tab-completed template for the request you are about to send. Set the values you want. In a service request from the command line, all arguments must be passed, however if you do not wish to set certain agruments, simply make sure they are set to their default empty values from the table below, then PRob will interpret them as defaults.

| Type | Default Empty |
| ---- | ------------- |
| bool | false |
| int  | 0     |
| float | 0.0 |
| array | [] |
| string | '' |

To call a service from a node, look at the following example nodes:

##### C++
* A node calling services [directly from the main function without classes.] (https://github.com/fp-robotics/myp_ros/blob/master/src/example_all_in_one.cpp)
* A node calling services [through a constructed class](https://github.com/fp-robotics/myp_ros/blob/master/src/example_include.cpp) defined in [a separate file.](https://github.com/fp-robotics/myp_ros/blob/master/src/ExampleClass.cpp)

##### Python
* A node calling most of the services [without using many arguments.](https://github.com/fp-robotics/myp_ros/blob/master/scripts/example.py)
* A node calling some of the services [using more argument options.](https://github.com/fp-robotics/myp_ros/blob/master/scripts/another_example.py)


___
[Previous Tutorial <<< Topics: Receiving information from PRob](https://github.com/fp-robotics/myp_ros/wiki/Topics:-Receiving-information-from-PRob)  
[Next Tutorial >>> Actions: Giving advanced commands to the PRob](https://github.com/fp-robotics/myp_ros/wiki/Actions:-Giving-advanced-commands-to-the-PRob)