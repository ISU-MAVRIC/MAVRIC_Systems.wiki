# Introduction
This class sets up the CAN communication for the project with a ROS node. This class leverages other helper classes, like `drive_control.py` that abstract the process of assigning the CAN IDs and power of each drive train wheel.

# How it works

## Contstructor
```Python
def __init__(self) -> None:
      super().__init__('can_control')
      self.bus = SparkCAN.SparkBus(channel="can0", bustype='socketcan', bitrate=1000000)
      self.drive_control = DriveControl(self.bus)

      """
      Syntax
          self.create_subscription(<Message Type>, <Topic>, <Call Back Function>, <QOS>)
      """
      self.drive_train_subscription = self.create_subscription(DriveTrain, 'drive_train', self.drive_listener, 10)
```
This creates the node. It also creates a connection to the `SparkBus` and creates the 'drive_control' using the `SparkCAN` library. Finally, it creates a subscription with ROS.

## Call back function:
```Python
 def drive_listener(self, msg : DriveTrain) -> None:
        """
        Called whenever new drive train data is received from ROS.
        """
        self.drive_control.set_velocity(msg)
```
A call back function is called whenever data is received. In this case, this call back function is used when declaring the subscription in the previous part. This effectively means, the node subscribes (or listens) to data and automatically calls the callback function to update the `drive_control` velocity.