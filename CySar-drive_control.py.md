# Introduction
This class just sets up a communication to the Drive Train, using the `SparkCAN` library. The library enables communication to the SparkMax ESC the Rover uses.

## How it works

### CAN IDs
``` Python
FLD = 4
FRD = 6
BLD = 1
BRD = 3
```
These a global variables that set the us which CAN ID each wheel has. In this case, the front left wheel has a CAN ID of `4`.

### Contructor
```Python
def __init__(self, bus : SparkBus):
        self.bus = bus
        self.FLMotor = self.bus.init_controller(FLD)
        self.FRMotor = self.bus.init_controller(FRD)
        self.BLMotor = self.bus.init_controller(BLD)
        self.BRMotor = self.bus.init_controller(BRD)
```
This initializes a SparkBus controller for each wheel.

### Velocity Method
```Python
def set_velocity(self, msg : DriveTrain):
        self.FLMotor.percent_output(msg.front_left)
        self.FRMotor.percent_output(INVERTED * msg.front_right)
        self.BLMotor.percent_output(msg.back_left)
        self.BRMotor.percent_output(INVERTED * msg.back_right)
```
This method just sets the output power of each wheel. It takes a `DriveTrain` message we defined earlier as input to assign the values.