# Introduction
This will cover launching a ROS project with a ROS 2 styled workspace

>[!NOTE]
This covers the specific SparkCAN package in the repository. You can follow the general steps for any ROS 2 styled workspace, but not with older, ROS 1 styled workspaces. This approach differs from launching the current, functional CySar drive train implementation.

# Retrieving MAVRIC's ROS Workspace
Clone the MAVRIC repository
```bash
git clone https://github.com/ISU-MAVRIC/MAVRIC_Systems
```

Then move into the Foxy Workspace
```bash
cd ros2_ws_Foxy
```

# Building and launching the project
Build the project with:
```bash
colcon build
```

Then source the workspace
```bash
source install/setup.bash
```

Then install dependencies with ROSDEP, (this isn't always needed)
```bash
rosdep install -i --from-path src --rosdistro foxy -y
```

Now launch the project with the included launch file
```bash
ros2 launch spark_can master_drive.launch.py
```

Where:
- `spark_can` is the package in the workspace
- `master_drive.launch.py` is a launch file in the workspace

> [!Important]
If the project fails to build or launch, ensure you have sourced the `setup.bash` files and installed all dependencies first. Remember that you must reinitialize the CAN device after every restart. If you still have trouble, use the included dev containers in the repository.
