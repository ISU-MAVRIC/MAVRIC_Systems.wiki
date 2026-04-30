These are the settings are derived from offical [Cube Mars specifications](https://www.cubemars.com/product/ake80-8-kv30-quasi-direct-drive-actuator.html) and recommended [ODrive calibration settings](https://docs.odriverobotics.com/v/latest/articles/motor-parameters.html#picking-values).

### Power Supply Settings:
Apply these to your power supply. These aren't ODrive settings you configure.
- 24v
- 10A limit
### Motor Settings:
These are ODrive settings. You may use the GUI to configure them
- High current
- Pole Pairs: 21
- KV: 30
- Current Limit: 4.8
- Motor calibration  current: 3a
- MotorCalibration voltage: 3v
- Motor Lock-in spin current: 6a

## Encoder Configuration
<img width="674" height="567" alt="image" src="https://github.com/user-attachments/assets/9fe5716d-311d-40b0-bb2f-897b28dd33cd" />

You must build an enclosure to allign the ODrive S1's magnetic encoder sensor with the Cube Mars's magnet. Alternatively, you can use a ODrive OA1 or another encoder.

It should:
- Have bottom center of the ODrive mounted on the flat side of the motor
- Have a small gap between the ODrive and motor to ensure motor movement isn't effect
- Be within 1mm of the motors magnet.
- Be stable. Small distruption in alignment will throw off the encoder.