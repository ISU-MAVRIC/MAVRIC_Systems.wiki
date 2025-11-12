# Disabling Built in Drivers
Example `i2cdetect` output from Bus 1:
```bash
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f

00:                         -- -- -- -- -- -- -- -- 

10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

20: -- -- -- -- -- UU -- -- -- -- -- -- -- -- -- -- 

30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

40: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

70: -- -- -- -- -- -- -- --
```

Spaces showing `UU` in a `i2ddetect` scan indicate that address is being taken by a driver. You can disable the  Jetson's Driver on Bus 1 at address `0x40`, if needed
```
echo 1-0040 | sudo tee /sys/bus/i2c/drivers/ina3221/bind
```
This driver is responsible for CSI Camera's we won't use. This command is not permanent.

Do not disable the driver at `0x20` on Bus 1, it provides more important power and `usbc` functions.

Bus 7 is fully free and doesn't have any drivers.

## Scanning I2C Devices
First, to wire I2C devices, look at the [Jetson's Pin Outs](https://developer.download.nvidia.com/embedded/images/jetsonOrinNano/user_guide/images/jonano_cbspec_figure_3-1_white-bg.png#only-light)

### I2C detect
Scan Bus 7, from I2C pins 3 and 5
```bash
sudo i2cdetect -y -r 7
```

Scan Bus 1, from I2C pins 27, 28
```bash
sudo i2cdetect -y -r 1
```

### Devices Not Appearing
If your device doesn't appear in the scans, it may still be working. This is a known issue for Adafruit MS8067 Moisture Sensors we use.

**Try:**
```bash
# Test the humidity chip (0x40) on bus 1
sudo i2cget -y 1 0x40 0xE7 b

# Test the pressure chip (0x76) on bus 1 by reading its PROM
sudo i2cget -y 1 0x76 0xA2 w

# Test the humidity chip (0x40) on bus 7
sudo i2cget -y 7 0x40 0xE7 b

# Test the pressure chip (0x76) on bus 7
sudo i2cget -y 7 0x76 0xA2 w
```
If you get responses, the devices are active and listening.

## Running Code for invisible I2C Devices
If your I2C device isn't being detected with `i2cdetect`, you may need to modify your code. Generally, code that directly uses a specific I2C bus and address without probing should work. This means you may need to develop your own library, or modify a provided library to disable I2C probing.

Example for Adafruit MS8607:
```Python
import adafruit_bus_device.i2c_device as i2c_device

# Properly override BEFORE any instance is created
def _no_probe(self):
	pass
	
# override the mangled private name
i2c_device.I2CDevice._I2CDevice__probe_for_device = _no_probe 

import board, busio
from adafruit_ms8607 import MS8607

i2c = busio.I2C(board.SCL, board.SDA)
sensor = MS8607(i2c)

print("Pressure: %.2f hPa" % sensor.pressure)
print("Temperature: %.2f C" % sensor.temperature)
print("Humidity: %.2f %% rH" % sensor.relative_humidity)
```
