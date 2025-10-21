# Introduction
The `package.xml` file defines the dependencies and build tools for a ROS project. The automatically generated one with every project is a good starting point, but may need to be augmented for the project. In the case for this project, it uses a auto generated one, with minimal modifications.

# The Structure

## Authors, versions, description
```xml
  <name>cysar</name>
  <version>0.1.0</version>
  <description>Ros2 Package for controlling CYSAR</description>
  <maintainer email="idenning@iastate.edu.com">cysar</maintainer>
  <license>BSD</license>
```
In the file, you should fill out these areas to identify the project.

## Dependencies and Build Tools:
```xml
  <buildtool_depend>ament_cmake</buildtool_depend>

  <buildtool_depend>rosidl_default_generators</buildtool_depend>
  <exec_depend>rosidl_default_runtime</exec_depend>
  <member_of_group>rosidl_interface_packages</member_of_group>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>
```
You can declare your dependencies and build tools here. The default ones are usually all you need.

## Build Type
```xml
 <export>
    <build_type>ament_cmake</build_type>
 </export>
```
You declare how your project is built here. In this case, we use a cmake to build our project.