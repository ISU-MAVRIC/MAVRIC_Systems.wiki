> [!NOTE]
This project uses a much more simplified version of CySar's code. It removes all components unnecessary for running the drive train through the command line.

# Introduction
> [!IMPORTANT]
These explanations assume basic Python and ROS2 knowledge. Our documentation will never teach you all coding and ROS concepts to a deep level. YOU need to put effort to learn and use official documentation to understand and maintain the project.

CySar's drive train only uses four wheels, without normal steering capabilities. Because of this, the Rover can only move backwards and forwards with the code. The project was made for ROS2 Foxy, but still uses a ROS1-inspired style for some of its organization and implementation.

The implementation uses MAVRIC's `SparkCAN` library to communicate with the Spark Max ESCs that communicate with the Rovers' wheel motors. It leverages this library, along with ROS, to establish communication with two nodes. One node, `teleop` handles user-input controls, while the other node, `can_control` handles hardware communication with the `SparkCAN` library.

Because this implementation strips out the `ROSBridge` communication capabilities, it's only functional with ROS2 terminal commands.

# General Implementation
<img width="1603" alt="image" src="https://github.com/user-attachments/assets/737c338e-57e2-49d2-a338-0b926f019f10" />


## The Diagrams shapes are interpreted as follows:
- Rectangles are nodes
- Diamonds are topics
- Circles are Python files and libraries

## The diagram shows:
- The `teleop` node publishes `DriveTrain.msg` messages to the topic `drive_train`.
- The `can_control`node subscribes to the `drive_train` topic, and recieves `DriveTrain.msg` messsages.
    - `can_control` uses `drive_control.py`s library function, `set_velocity()` and passes `DriveTrain.msg` for `drive_control.py` to handle communicating with the Rovers drive train.
- `drive_control.py` calls the `SparkCAN` library's function, `percent_output()` and passes in `DriveTrain.msg` values to directly send the desired output power to the Spark Max ESCs, which sets the power output of Rover's wheels.

