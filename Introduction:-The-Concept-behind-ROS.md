# What is ROS?
ROS stands for Robot Operating System and according to the ROS [website](http://www.ros.org/about-ros/):
>The Robot Operating System (ROS) is a flexible framework for writing robot software. It is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robotic platforms.

In more simple terms, ROS is a system which runs code in a specific way designed to improve robot software development. If a robot's different parts of code are the athletes of a team, ROS is the coach. The coding languages which ROS supports are Python and C++ and these can be used together in the same system.

# A Simple Example
Let us continue with the sporting analogy, where on one side we have a football team and coach, and on the other side we have a drone with some code and ROS.

### Interaction Between Parts of Code
The striker knows how to shoot and the midfielder how to pass, but the coach makes sure these players interact with each other so that they work together best. The midfielder could obviously simply kick to where he thinks the striker should be every time, but without defined tactics enforced by a coach, this will not be robust to different defenses.

In the same way the drone's motor controller software (striker) knows how to generate output from the propeller motors and the hover software (midfielder) knows how to generate propeller commands to keep the drone stable. ROS (coach) makes the hover software send propeller commands in a certain way and makes the motor controller software receive propeller commands in a certain way.

One could simply write this all in one block of code and be done with it, but just say your motor controller requires C++ and to run at a particular rate whereas your hover software uses a Python module and can only run at a slower rate. With ROS these things are handled by having the code bound to a shared form of communication which is designed to deal with these types of issues.

### Expanding Modularity
The coach also enforces a game plan i.e a set of rules or convention every player on the team must abide by so that if a new player enters the team, they can (and must) quickly adapt to the same style without having to change much else within the rest of the team.

The same benefit applies to using ROS. If you are bored with your drone hovering in the same spot forever, and want to write some software which can also fly the drone in a circle, you go ahead and write some code to produce the appropriate propeller commands. If you writing the software for a ROS system, you will know that the code will have to send its commands in a particular way, you will also know it will have to follow some rules ROS enforces for where the files are located and how they are built.

Whilst it may cause some extra hassle for first-time ROS users, you can now easily switch between or combine your hover and circle code without interfering with one another. If you go away on holidays and let your friend install new propellers with entirely new controller software, you know they had to write it in the same format, and so when you return you can immediately continue using your past hover and circle code as well as perhaps a new piece of software you write on your yacht in the Bahamas.

### ROS is not your mother
At the end of the day, ROS can't make you use this nice game plan it has for you. If you want to write everything in a single block of code and run it with ROS it will work as if you were just running the native C++/Python file. This means there is some onus on developers to comply with convention, however you also then have the freedom to do un-ROS-like things when it suits you (maybe your shot from halfway will go in).

# Benefits
### Collaboration
As detailed above using ROS promotes good, similarly styled, modular code that makes working in teams and experimenting much easier and efficient.

### Multiple Machines
Not only within your robot do the communication benefits apply but with every machine setup on the same network, meaning robots can talk to each other smoothly and you can talk to any ROS robot without having any access to its code.

### Information and Debugging
Since all the information is being passed between code in a define way, you have real-time access to it as well, meaning you can very easily get information on every aspect of your robot at the moment it is happening. ROS also has a logging system meaning you can know what went wrong where and when regardless of the language it was in. You essentially have access to the coaches commentary at game time as well as all the medical staff!

### Open Source
Ros has a widely ranged database of tools and functions contributed to by the open source community which can be used by any ROS user. There is no need to re-write code specific to your robot if it is already out there and working in ROS, saving you lots of time and effort. 

# Tradeoffs
### Network Security
If you want to run ROS on multiple machines and communicate between them, you must either turn off your firewall or establish a VPN connection between said machines. This means you cannot implement stringent network security protocols at the same time.

### 
___
[Previous Tutorial <<< Installation: Getting ROS on your machine](https://github.com/fp-robotics/myp_ros/wiki/Installation:-Getting-ROS-on-your-machine)  
[Next Tutorial >>> Catkin: Organizing and building your code](https://github.com/fp-robotics/myp_ros/wiki/Catkin:-Organizing-and-building-your-code)