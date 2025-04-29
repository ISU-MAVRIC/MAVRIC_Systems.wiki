Follow the instructions on the [ROS Documentation](https://docs.ros.org/en/foxy/Installation/Alternatives/Ubuntu-Development-Setup.html), of the same commands here

On your VM, go to the terminal and run:

```
locale  # check for UTF-8 && \
sudo apt update -y && sudo apt install -y locales && \
sudo locale-gen en_US en_US.UTF-8 && \
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 && \
export LANG=en_US.UTF-8 && \
locale  # verify settings && \
sudo apt install -y software-properties-common && \
sudo add-apt-repository universe && \
sudo apt update -y && sudo apt install curl -y && \
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg && \
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null && \
sudo apt update -y && \
sudo apt upgrade -y && \
sudo apt install -y ros-foxy-desktop python3-argcomplete && \
sudo apt install -y ros-dev-tools && \
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc && \
exec bash
```
