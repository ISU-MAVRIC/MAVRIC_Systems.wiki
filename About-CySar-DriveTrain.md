> [!NOTE]
This project uses a much more simplified version of CySar's code. It removes all components unnecessary for running the drive train through the command line.

# Introduction
CySar's drive train only uses four wheels, without normal steering capabilities. Because of this, the Rover can only move backwards and forwards with the code. The project was made for ROS2 Foxy, but still uses a ROS1-inspired style for some of its organization and implementation.

The implementation uses MAVRIC's `SparkCAN` library to communicate with the Spark Max ESCs that communicate with the Rovers' wheel motors. It leverages this library, along with ROS, to establish communication with two nodes. One node handles user-input controls, while the other node handles hardware communication with the `SparkCAN` library.

Because this implementation strips out the `ROSBridge` communicated capabilities, it's only functional with ROS2 terminal commands.