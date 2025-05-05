> [!NOTE]
CySar uses an XML-based launch file based on ROS 1. This differs from Python-based launch files that are best practice for ROS 2.

The format of launch files is simple and straight forward as follow:
```xml
<launch>
  <node pkg="cysar" exec="teleop.py" name="teleop">
    <param name="max_speed" value="1.0"/>
  </node>
  <node pkg="cysar" exec="can_control.py" name="can_control"/>
</launch>
```

# How it line works:

## Node Declaration Syntax
` <node pkg="cysar" exec="teleop.py" name="teleop">`
- `node pkg="cysar"` tells us the node belongs in the package, `cysar`
- `exec="teleop.py"` tells us to use the Python script, `teleop.py`
- `name="teleop"` tells ROS that we're naming the node `teleop`

## Parameters

`<param name="max_speed" value="1.0"/>`
- `param name="max_speed"` is the name of the parameter we're assigning
- `value="1.0"` is the value we're assigning the parameter



