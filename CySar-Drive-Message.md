For the drive train, CySar uses a custom message file to communicate between nodes as follows:

```yml
float32 front_left
float32 front_right
float32 back_left
float32 back_right
```

The format for declaring a message is: `<data type> <message name>`


# Example:
So a publishing command like:

```bash
ros2 topic pub /drive_train cysar/msg/DriveTrain \ 
"{front_left: 0.1, front_right: 0.1, back_left: 0.1, back_right: 0.1}"
```

Assigns the `front_left`, `front_right`, `back_left`, and `back_right` to a `float32` value of `0.1` in a message.
