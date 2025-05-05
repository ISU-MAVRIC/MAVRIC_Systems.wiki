# Installing ROS 2 Foxy

> [!TIP]
If you're using the provided `.devcontainer` setups, you do not need to do this. The containers are already preconfigured with all dependencies.

Follow the instructions on the [ROS Documentation](https://docs.ros.org/en/foxy/Installation/Alternatives/Ubuntu-Development-Setup.html), or the same commands here

On your VM, go to the terminal and run all of these commands at once to install ROS 2 Foxy. It will also source the ROS2 setup script into your bash automatically.

```bash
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

# Installing Dependencies:

## Install Python Package Manager for Python libraries, `rosbridge` for connecting with the base-station, and `iproute2` for setting up a virtual CAN.
```bash
apt-get install -y \ 
iproute2 && \
python3-pip && \
ros-foxy-rosbridge-suite
```

## Install Python Dependencies with PiP
```bash
pip3 install --no-cache-dir \
    setuptools \
    python-can \
    numpy \
    bson \
    pymongo \
    pyyaml \
    bitstring
```

## Setting up CAN

> [!IMPORTANT]
You must set up the CAN after every reboot. If the `modprobe can` commands fails, you may ignore it as long as the other commands successfully run.

```bash
sudo modprobe can
sudo ip link add dev can0 type vcan
sudo ip link set up can0
```


