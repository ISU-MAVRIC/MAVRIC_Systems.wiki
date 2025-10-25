# Drive and Arm Specification

Created by: Andrew
Last updated time: October 23, 2025 7:53 PM
Created at: October 20, 2025 3:22 AM

## CAN IDs

```python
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

```python
# Claw PWM Channel
# Can be changed by plugging into different PWM port
CLAW_CHANNEL = 1
```

## Recommended Base Power Outputs

```python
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
CLAW_SPEED = 1 # Uses ServoKit
```

## Power Output Directions

### Drive System

|  | + | - |
| --- | --- | --- |
| `FLD_ID = 1` | FORWARD | BACKWARD |
| `FRD_ID = 6` | BACKWARD | FORWARD |
| `BLD_ID = 5` | FORWARD | BACKWARD |
| `BRD_ID = 3` | BACKWARD | FORWARD |

### Steer System

*Unknown, but you should probably use `.position_output()` instead*

|  | + | - |
| --- | --- | --- |
| `FLS_ID = 7` | ? | ? |
| `FRS_ID = 10` | ? | ? |
| `BLS_ID = 9` | ? | ? |
| `BRS_ID = 2` | ? | ? |

### Arm System

*CLAW uses the Adafruit ServoKit Library with PWM, not the SparkCAN library*

|  | + | - |
| --- | --- | --- |
| `SHOULDER_PITCH_ID = 11` | UP | DOWN |
| `SHOULDER_ROT_ID = 12` | RIGHT | LEFT |
| `ELBOW_PITCH_ID = 13` | DOWN | UP |
| `WRIST_PITCH_ID = 14` | UP | DOWN |
| `WRIST_ROT_ID = 15` | LEFT | RIGHT |
| `CLAW`, `BUS = 1` | OPEN | CLOSE |

# Steering Specification

## About Positioning:

At start up, the motors have a default position of `0`. You should align the wheels to be straight before startup. The positioning feedback is also relative, so it’s not precise.

## Steering Positions:

### Straight Position:

```bash
FLS.position_output(0)
FRS.position_output(0)
BLS.position_output(-0)
BRS.position_output(-0)
```

### Left Turn (Relative, change later)

```bash
FLS.position_output(-5)
FRS.position_output(-5)
BLS.position_output(5)
BRS.position_output(5)
```

### Right Turn (Relative):

```bash
FLS.position_output(5)
FRS.position_output(5)
BLS.position_output(-5)
BRS.position_output(-5)
```

### Tank (In Place Rotation)

```bash
FLS.position_output(7)
FRS.position_output(-7)
BLS.position_output(-7)
BRS.position_output(7)
```

# Arm Message:

`ArmData` msg used in ROS 1 code, new `Arm` msg for ROS 2 is here:

```bash
float32 shoulder_pitch
float32 shoulder_rot
float32 elbow_pitch
float32 wrist_pitch
float32 wrist_rot
float32 claw
```

```bash
ros2 topic pub /arm_control mavric_msg/msg/Arm \
"{shoulder_pitch: 0,
 shoulder_rot: 0,
  elbow_pitch: 0, 
  wrist_pitch: 0,
  wrist_rot: 0,
  claw: 0
  }"
```

```bash
ros2 topic pub /arm_control mavric_msg/msg/Arm \
"{shoulder_pitch: 0,
 shoulder_rot: 0,
  elbow_pitch: 0, 
  wrist_pitch: 0,
  wrist_rot: 0,
  claw: 1
  }"
```