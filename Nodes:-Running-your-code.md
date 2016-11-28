We will now learn how to run your C++ or Python code under ROS by using _nodes_.

# C++
Let's say that you have a simple C++ program that adds to integers and prints the result:
```cpp
#include <stdio.h>

// Main loop
int main()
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

### Compiling
To start with, let's put this code somewhere. If you have followed the previous tutorial and created a *myp_ros_tutorial* package, there should already be an automatically generated directory names _src_ inside *myp_ros_tutorial* directory. This is where we place all the source code for C++ executables. Go ahead and copy the above code snippet into a file named _adder.cpp_ inside *~/catkin_ws/src/myp_ros_tutorial/src*.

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