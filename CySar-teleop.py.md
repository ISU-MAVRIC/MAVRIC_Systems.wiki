# Introduction
`teleop.py` is the main entry point for the project that sets up controls. Because our implementation does use controls, the `teleop` class actually doesn't do much but declare things, so we'll focus on the overall concepts for this file.

# How it works

## Declaring the class
On line `17` of the file, we declare a class by calling,   
```Python
class Teleop(Node):
```

**This:**
- Creates a class called `teleop`
- Inherits methods from the [ROS2 Node class](https://docs.ros2.org/foxy/api/rclcpp/classrclcpp_1_1Node.html)

## Initializing the Node:

### Declaring the Contructor:
```Python
def __init__(self) -> None:
``` 
declares a constructor for the object class.

### Calling the Super class constructor:
```Python
super().__init__('Teleop')
``` 
calls the super class constructor to create a ROS2 node. In this case, we name it `Teleop`.

### Variable Assignment
```Python
# Variables
self.drive_train = DriveTrain()
self.mode : str = "Drive"
```
Assigns a variable to the class instance within the constructor. In this case, `drive_train` is a variable assigned to an instance of the `DriveTrain()` class, and the `self.` that precedes the assignment tells us that the variable belongs to our class.

### Publisher
```Python
"""
Syntax
    self.create_publisher(<Message Type>, <Topic>, <QOS>)
"""
self.drive_train_publisher = self.create_publisher(DriveTrain, 'drive_train', 10)
```
This creates a publisher. It effectively means that our node will be able to send messages to other nodes.


### Parameters
```Python
"""
Syntax
    self.declare_parameter(<name>, <value>)
""" 
self.declare_parameter('max_speed', '1.0')
```
This declares a parameter for our node. These parameters can affect the behavior of a node; in this case, it limits the maximum wheel speed to a value of `1.0`.
