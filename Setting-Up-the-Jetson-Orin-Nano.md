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


## Static IP Setup
```
nmcli con show

nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8 1.1.1.1"

nmcli con up "Wired connection 1"
```
You can replace the IP, `192.168.1.50` as needed. You may want to avoid using the same IPs, such as `192.168.1.10` if you SSHed into our old TX2, as your computer will automatically reject the connection and warn you of a Man in The Middle attack. Delete your saved SSH profiles to fix it.

### How to SSH
```
ssh mavric@mavric-desktop.local
```
or
```
ssh mavric@192.168.1.50
```
Username and Password is `mavric`
