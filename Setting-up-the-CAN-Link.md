The Rover's software setup differs somewhat from the provided dev containers. One difference is setting up the CAN device.

If you run:
```
ip addr
```

You will that the `CAN0` device is `DOWN`. In order to turn it on, run:

```
sudo ip link set can0 type can bitrate 1000000 && \
sudo ip link set up can0
```

Now the CANable should be up and ready for ROS to communicate with it.