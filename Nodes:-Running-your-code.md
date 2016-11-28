We will now learn how to run your C++ or Python code under ROS by using _nodes_.

# C++
Let's say that you have a simple C++ program that adds to integers and prints the result:
```cpp
#include <iostream>

int main()
{
  int a, b, sum;
  a = 1;
  b = 2;
  sum = a + b;
  printf("%d + %d = %d", a, b, sum);
}
```