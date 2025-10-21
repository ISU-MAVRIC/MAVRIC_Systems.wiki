## CAN IDs
```Python
# Drive Motors
FLD_ID = 1
FRD_ID = 6
BLD_ID = 5
BRD_ID = 3
  
# Steer Motors
FLS_ID = 7
FRS_ID = 10
BLS_ID = 9
BRS_ID = 2
  
# Arm Motors
SHOULDER_PITCH_ID = 11
SHOULDER_ROT_ID = 12
ELBOW_PITCH_ID = 13
WRIST_PITCH_ID = 14
WRIST_ROT_ID = 15
```

## PWM Channels
```Python
# Claw PWM Channel 
# Can be changed by plugging into different PWM port
CLAW_CHANNEL = 1 
```

## Recommended Base Power Outputs
```Python
# Drive Speed
MAX_DRIVE_SPEED = 0.2
NORMAL_DRIVE_SPEED = 0.1
MIN_DRIVE_SPEED = 0.05

# ARM SPEEDS
SHOULDER_PITCH_SPEED = 1
SHOULDER_ROT_SPEED = 0.2
ELBOW_PITCH_SPEED = 0.5
WRIST_PITCH_SPEED = 0.1
WRIST_ROT_SPEED = 0.2
CLAW_SPEED = 1
```


## Power Output Directions

### Drive System

|              | +        | -        |
| ------------ | -------- | -------- |
| `FLD_ID = 1` | FORWARD  | BACKWARD |
| `FRD_ID = 6` | BACKWARD | FORWARD  |
| `BLD_ID = 5` | FORWARD  | BACKWARD |
| `BRD_ID = 3` | BACKWARD | FORWARD  |

### Steer System
*Unknown, but you should probably use `.position_output()` instead*

|               | +   | -   |
| ------------- | --- | --- |
| `FLS_ID = 7`  | ?   | ?   |
| `FRS_ID = 10` | ?   | ?   |
| `BLS_ID = 9`  | ?   | ?   |
| `BRS_ID = 2`  | ?   | ?   |

### Arm System
*CLAW uses the Adafruit ServoKit Library with PWM, not the SparkCAN library*

|                          | +     | -     |
| ------------------------ | ----- | ----- |
| `SHOULDER_PITCH_ID = 11` | UP    | DOWN  |
| `SHOULDER_ROT_ID = 12`   | RIGHT | LEFT  |
| `ELBOW_PITCH_ID = 13`    | DOWN  | UP    |
| `WRIST_PITCH_ID = 14`    | UP    | DOWN  |
| `WRIST_ROT_ID = 15`      | LEFT  | RIGHT |
| `CLAW`, `BUS = 1`        | OPEN  | CLOSE |
