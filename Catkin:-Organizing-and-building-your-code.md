# Welcome to the MyP ROS Wiki!
# Contents
* [Catkin](#catkin)
* [Worskpaces](#workspaces)
* [Packages](#packages)

<a name="catkin"></a>
#Catkin
ROS uses a build tool called _catkin_ to organize its files, handle dependencies and compile C++ code as well as some other formats.

Using _catkin_, requires you to store your files in a particular way, otherwise your code will not compile. The reason for this is so that _catkin_ can easily find the appropriate files, compile them if need be, and then make them available to ROS to be run.

In this tutorial we will use _catkin tools_ to more easily use _catkin_. It can be installed using:
```sh
sudo apt-get install python-catkin-tools
```
or with pip using:
```sh
pip install catkin_tools
```

<a name="workspaces"></a>
# Workspaces
All your code needs to be organized into what is called a _catkin workspace_. Your _catkin workspace_ is essentially the top level directory from which _catkin_ starts searching and building. You can name your workspace anything you like, and put it anywhere, however the convention is to append a "_ws" to the name. 

From here on we will name our workspace *catkin_ws* and place it in the home directory. If you are following this tutorial using a different name and location, remember to replace all instances of `~/catkin_ws` with the correct name and path to your own workspace.

### Creating a workspace
To create a workspace you simply need to:
* Create the workspace directory
* Create a second directory inside named _src_ which will hold all the source code
* From a terminal, `cd` into the _src_ directory and run `catkin_init_workspace`

These steps can be achieved with the following commands:

```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
```

You now have a _catkin workspace_. It is empty, we will discuss where to put your code shortly, however let us first learn how to build your workspace and make it available to ROS.

### Building your workspace
Whenever you want to build your code, you simply need to run the command `catkin build` from within any directory in that workspace. Then, _catkin_ will automatically generate some directories and place your compiled code in them. It also generates a script named *setup.bash* which makes your code available by appending the relevant paths.

**The first time** you run `catkin build` it must be from within the root directory. After this it may be run from anywhere inside your workspace. Let us do this now on our empty workspace:
```
cd ~/catkin_ws
catkin build
```

You will notice that three directories have been generated: _build_, _devel_, and _log_. You do not need to worry about the exact contents of these directories. Just know that _log_ holds the log of the most recent build and _devel_ is where your compiled code as well as the _setup.bash_ script is stored.

### Cleaning your workspace
In some cases, you may want re-build your workspace from scratch. One possible reason, is to test whether your workspace would build on another person's computer for the first time, to make sure you have not forgotten to specify a dependency.

To clean your workspace, simply run `catkin clean` from anywhere within the workspace and _catkin_ will ask you if you would like to remove the _build_, _devel_ and _log_ directories. Answering yes will leave you with a clean slate ready to build again.

### Sourcing your workspace
As mentioned, the _setup.bash_ script appends the relevant paths to make your code available to run with ROS. Therefore in order for your executable code to become available you must source this script with `source ~/catkin_ws/devel/setup.bash` in every terminal which you would like to use it. It is probably a good idea to make your workspace available in every terminal, to do this we edit the _.bashrc_ file in your home directory:
```
echo "source ~/catkin_ws/devel/setup.bash" > ~/.bashrc
```
Now every time you open a terminal, everything you last built in your workspace will be available. In the next tutorial, we will write some code that we will need to build, so before we do so let us lastly learn where we put this.

<a name="packages"></a>
# Packages
Your source code within your _catkin workspace_ must be organized into _packages_. A package is a collection of software which shares similar functionality and relevance. It is good practice to split your software into packages where you see parts of it that is not specific to the rest.

For example, you may choose to put all your software for a drone into a single package, but if you then write some further code which controls a mountable camera, it is probably best to place the camera software in a separate package. This means you will be forced to write your camera software more generally, and so if you later build a land rover which also mounts a camera, you can easily reuse the camera package.

Whilst you have not created any packages yet, when you installed ROS, all the libraries you will be using in either C++ or Python are installed as packages and automatically made available by the `source` command you added to your _.bashrc_ after installing.

### Creating a package
To create a package, you use the `catkin_create_pkg` command inside the _src_ directory of a _catkin workspace_. A general example of this command is:
```
catkin_create_pkg <package_name> <dependencies>
```
Where `<package_name>` is any name you choose and `<dependencies>` are the other packages your package depends on. If you forget dependencies, or later develop new ones, do not worry, you can easily add them later on.

Let us create our first package now. We will choose _myp_ros_tutorial_ as the name and the dependencies will be _roscpp_, _rospy_ and *std_msgs*. The first two are the ROS libraries in C++ and Python respectively, whilst *std_msgs* is a pre-installed package which contains some simple ROS Messages. You will learn about ROS Messages a bit later, for now, create the package with:
```
cd ~/catkin_ws/src
catkin_create_pkg myp_ros_tutorial roscpp rospy std_msgs
```
You can build this package with `catkin build`.

### Stacks
Packages do not need to be placed directly in the _src_ directory, as long as they are somewhere within the _src_ directory. This means you can bring another level of organization to your software using _stacks_. A stack is simply the name of a group of related packages. Just say you develop a filming system with your drone and land rover, you can organize your drone, land rover and camera packages into a stack to easily deploy and maintain dependencies.

The general layout of a _catkin workspace_ is outlined below. Do not worry too much about parts you do not understand, but you may want to come back to this layout as a reference later on.
    
    - /catkin_ws (main directory, can have any name, ends in _ws by convention)

        - CMakeLists.txt (autogenerated by running catkin_init_workspace in /catkin_ws/src

        - /devel (autogenerated by building)
        
        - /build (autogenerated by building)

        - /log   (autogenerated by building)

        - /src (the source folder that contains all your packages)
            - /package1 (autogenerated by calling catkin_create_pkg name dependencies in /catkin_ws/src)

                - /src (autogenerated by above call source folder where c++ code is placed)

                - /include (autogenerated by above call source folder where c++ libraries are placed)

                - /scripts (user created folder where python code is placed by convention)

                - /nodes (optional user created folder where python executables are kept separately)

                - /msg (user created folder where *.msg files are placed)

                - /srv (user created folder where *.srv files are placed)

                - CMakeLists.txt (autogenerated by catkin_create_pkg call and edited to control building)

                - package.xml (autogenerated by catkin_create_pkg call end edited to control building)

            - /package2 etc..

            - /stack1

                - package3 etc...

                - package4 etc...

It may seem complicated at first but _catkin_ allows for easy compilation, dependency handling and selective building. You can move packages in and out of your _catkin workspace_ and when done properly it enforces code to be written as modular and reusable as possible.

___
[Previous Tutorial <<< Introduction: The concept behind ROS](https://github.com/fp-robotics/myp_ros/wiki/Introduction:-The-Concept-behind-ROS)  
[Next Tutorial >>> Nodes: Running your code](https://github.com/fp-robotics/myp_ros/wiki/Nodes:-Running-your-code)