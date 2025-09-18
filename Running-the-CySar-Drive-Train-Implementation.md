# Introduction
MAVRIC switched to a four-wheel drive train system recently, so the drive train software now uses CySar's old code.

# Building and running

## Change into the `CyTemp` directory
This has the CySar work space in it.
```bash
cd CyTemp
```



Now build and run the code:
> [!IMPORTANT]
The CySar workspace doesn't use a typically ROS 2 workspace, you must use this order of building, sourcing, and launching the CySar project.

```bash
colcon build && \
source install/setup.bash && \
cd cysar/launch && \
ros2 launch teleop.launch
```
The following
- `colcon build` builds the ROS project files
- `source install/setup.bash` tells ROS that the current folder is the ROS Workspace
- `cd cysar/launch` moves into the cysar launch folder
- `ros2 launch teleop.launch` Tells ROS2 to launch the file, `teleop.launch`

Now this will run ROS 2, it's okay if there are some errors with the `operator_interface.py`. As long as the program runs without quitting, is should work fine.

 > [!IMPORTANT]
If you're running this on the rover, make sure the `CAN` is up and running. See [Setting up the CAN Link](Setting-up-the-CAN-Link). Also make sure you using ROS 2 Foxy.
```bash
source /opt/ros/foxy/setup.bash
```

## Moving the drive train
Because we aren't using a GUI for this yet, we need to use the command line to tell the wheels to move. We do this by publishing messages, of type `DriveTrain.msg`, into the ROS topic, `drive_train`.

Open a new terminal, and move into the `CyTemp` and source ROS again.
```bash
source /opt/ros/foxy/setup.bash && \
source install/setup.bash
```

Now use the command line  to publish messages to the Rover
```bash
ros2 topic pub /drive_train cysar/msg/DriveTrain "{front_left: 0.1, front_right: 0.1, back_left: 0.1, back_right: 0.1}"
```

> [!NOTE]
You can press `ctrl + c` to cancel a terminal process, so you can stop sending messages and interact with your terminal again.

The command tells ROS to publish to a topic, where
- `/drive_train` is the topic
- `cysar/msg/DriveTrain` is the ROS msg type
- `"{front_left: 0.1, front_right: 0.1, back_left: 0.1, back_right: 0.1}"` Is the format of the msg

> [!WARNING]
There is a large delay between running these commands and seeing the Rover's wheels move. Use caution when using these commands, and use the Rover shutdown switch if necessary.

## Verifying Published Messages
You can verify that these messages are successfully sent by opening a new terminal, sourcing the workspace, and running:
```bash
ros2 topic echo /drive_train
```

