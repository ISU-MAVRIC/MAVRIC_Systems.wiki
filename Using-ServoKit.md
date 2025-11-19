
## About:
We use [Adafruit PCA9685](https://learn.adafruit.com/16-channel-pwm-servo-driver) boards along with [Adafruit ServoKit](https://github.com/adafruit/Adafruit_CircuitPython_ServoKit) and its dependent libraries to move servos. Our system only uses standard positional servos, so we will ignore continuous servos here.

## Required Information:
Before you code your servo, it's best to gather the specific details of your Servo. We specifically want the actuation range, and the minimum and maximum pulse width's of your servos.

For example, the [Hi-tec HS 755HB](https://www.hiteccs.com/public/uploads/data_sheet/HCS_HS-755HB_Specsheetv2.2_1-1729893339.pdf) has:
- An actuation range of $\pm 60^\circ$, which is an actuation range of $120^\circ$ 
- A Minimum Pulse Width of $900 \,\mu\text{s}$ 
- A Max Pulse Width of: $1500 \,\mu\text{s}$

Although you can use ServoKit's default parameters just fine most of the time, taking these steps helps ensure Servos move correctly and safely.

## Using ServoKit
First, create your ServoKit object and servo:
```python
from adafruit_servokit import ServoKit

kit = ServoKit(channels=16)
servo = kit.servo[channel]
```

Now set the Pulse Width and Actuation Angle parameters:
```python
servo.set_pulse_width_range(MIN_PULSE_WIDTH, MAX_PULSE_WIDTH)
servo.actuation_range = ACTUATION_RANGE
```

Now move the servo
```python
servo.angle = ANGLE
```

### HS 755HB Example:
Here's an example of moving the HS 755HB, on the PCA9685 channel 1 pins, to $60^\circ$
```python
from adafruit_servokit import ServoKit

kit = ServoKit(channels=16)
servo = kit.servo[1]

servo.set_pulse_width_range(900, 2100)
servo.actuation_range = 120

servo.angle = 60
```