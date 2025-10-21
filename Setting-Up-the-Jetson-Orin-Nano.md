## Modifying the Kernel
Jetpack 6 doesn't ship with a `gsusb` driver to make our usb canable work automatically, so we must modify the kernel to add the driver.

https://github.com/jetsonhacks/jetson-orin-kernel-builder

https://github.com/lucianovk/jetson-gs_usb-kernel-builder

## Setting Up gsusb CAN

### Disable Jetsons Native GPIO CAN
```
echo "blacklist mttcan" | sudo tee /etc/modprobe.d/blacklist-mttcan.conf > /dev/null
```

or
```
sudo nano /etc/modprobe.d/blacklist-mttcan.conf
```

and add,
```
blacklist mttcan
```
You might need to reboot after this.

### Update canable to candlelight firmware
https://canable.io/updater/canable1.html

### Enable gsusb and CAN
```
sudo modprobe gs_usb && \
sudo ip link set can0 type can bitrate 1000000 && \
sudo ip link set up can0
```


## Jetson's I2C Setup
I2C is enabled by default, but you must have the `Jetson.GPIO` python library installed to use it.

### Install jetsonGPIO
```
pip3 install Jetson.GPIO
```

