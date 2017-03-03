# ROS Messages
### What is a ROS message?
ROS messages are simple data structures which contain information that is to be passed from one node to another. Each message is of a particular message type, which defines the type of information it stores. Message types are described in ROS's *.msg* format which is used to generate corresponding C++ headers and Python files at build-time to allow these messages to be used across either language.

A msg file has the following structure: