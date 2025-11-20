## About:
The Claw system uses a [Hi-tec HS785HB](https://www.hiteccs.com/actuators/product-details/HS-785HB) servo on a rack and pinion system. This means you must calibrate the angles while assembling the system. Our system assumes $0^\circ$ to be a starting position for closing.

## Existing Configuration:

The configuration is as follow:
```python
CLAW_MIN_ANGLE = 0.0   # Close Position
CLAW_MAX_ANGLE = 300.0 # Open Position

MIN_PULSE_WIDTH = 900
MAX_PULSE_WIDTH = 2100
ACTUATION_RANGE = 1890
```

Example use with Adafruit ServoKit:
```python
kit = ServoKit(channels=16)
servo = kit.servo[1]

servo.actuation_range = 1890
servo.set_pulse_width_range(900, 2100)

servo.angle = 300
```
