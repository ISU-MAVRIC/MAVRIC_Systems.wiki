>[!NOTE]
`CMakeLists.txt` should only be used in mixed (C++ and Python) or C++-specific ROS 2 packages.

# Introduction
The `CMakeLists.txt` tells ROS how to build the package and what packages to include. For the most part, the default CMakeLists.txt works fine, so we'll just highlight parts you may need to modify.

# Modifications

## Project Name
```cmake
project(cysar)
```
Ensure this matches your package name.

## Packages
```cmake
find_package(geometry_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)
```
This is where to list the packages you need included.

## Custom Messages
```cmake
# Find all msg files
set(rel_msg_files "")
file(GLOB msg_files msg/*.msg)
foreach(file ${msg_files})
  file(RELATIVE_PATH rel_msg_path "/home/cysar/Software/carlROS/cysar/" ${file})
  set(rel_msg_files "${rel_msg_files}" "${rel_msg_path}")
endforeach()

# Build all msg files
rosidl_generate_interfaces(${PROJECT_NAME}
  ${rel_msg_files}
)
```
If you're using custom messages, like we are. This is a way to find and build to add those custom messages.

> [!NOTE]
Custom messages are only available when building with a `CMakeLists.txt`. They are not available with Python-based builds.

## Installation Configuration
```cmake
# Copy over all src files/directories (not as executable)
install(
  DIRECTORY src/
  DESTINATION lib/${PROJECT_NAME}
  USE_SOURCE_PERMISSIONS
  FILES_MATCHING PATTERN "*"
)

# Copy over all src file as executables (Not directories)
file(GLOB src_files src/*)
foreach(file ${src_files})
  if(NOT IS_DIRECTORY "${file}" AND EXISTS "${file}")
    install(
      PROGRAMS "${file}"
      DESTINATION "lib/${PROJECT_NAME}"
    )
  endif()
endforeach()
```
This configures the installation. These essentially configure the installation of folders in the project as libraries, in this case, `SparkCAN_lib`. It maintained the structure and permissions of these libraries. Then it configures the installation of Python files that aren't libraries as executable to be run.

