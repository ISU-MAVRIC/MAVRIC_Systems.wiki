> [!TIP]
If you're using the provided `.devcontainer` setups, you do not need to do this. The containers are already preconfigured with all dependencies.

# Downloading a VM
You can download any VM you want, but we'll be using [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) for MacOS here.

> [!IMPORTANT]
> For VMware, you'll need to create a Broadcom account and then look through your available downloads. VMware Fusion (for Mac) and Workstation (for Windows) Pro are free for personal and educational use. VMware is the choice for its cost, ease of use, and performance compared to other VM software.

## Go to [Broadcom](https://www.broadcom.com/) and register for an account
![image](https://github.com/user-attachments/assets/6398f0d7-9efd-488c-a32e-cc6e56c20b52)

## Access VMware Cloud Foundation
![image](https://github.com/user-attachments/assets/645b1b75-cf67-4aed-8aa1-d1c5971cd6c9)

## Access My Downloads and VMware, Use Fusion for Mac and Workstation for Windows
![image](https://github.com/user-attachments/assets/cbc667d9-579c-4cc8-be21-f6600c05fafc)

## Select the latest version to download
![image](https://github.com/user-attachments/assets/8b153c18-a16d-4bb6-b83f-98b78c983716)

## Accept the condition and download
![image](https://github.com/user-attachments/assets/83370e8c-93b4-4d0b-9457-52b05f826cda)


# Downloading Ubuntu ISO
For ROS 2 Foxy, we need to install Ubuntu 20.04. We'll do a basic desktop install for our development environment for ease of use.

Go to [Ubuntu](https://ubuntu.com/download/alternative-downloads) and go to 20.04 Focal Fossa and download a desktop image. If you're on Apple Silicon, you need to download [Ubuntu Server](https://ubuntu.com/download/alternative-downloads) instead, then install the GUI.


# Installing Ubuntu
On VMware, click on create a new Virtual Machine, and upload you Ubuntu ISO into it
You can leave the default settings and continue with installing ubuntu.
![image](https://github.com/user-attachments/assets/0b9fc2cb-9d6a-4a3c-a604-a69721c21c13)




## Server Install (Apple Silicon)

### Select Try of Install Ubuntu
![image](https://github.com/user-attachments/assets/6f85f8cd-c5f6-4cbc-9f04-190bddb43358)

### Installation procedure
Once you boot, you will be in an interactive command line. Use your direction arrows and enter to navigate. Inputting text is still done through the keyboard as usual. Press Enter to move on, or the up and down arrows to select a different language.

![image](https://github.com/user-attachments/assets/0e02cad9-46c6-4a48-b2b2-53b17e518d2e)
#### Here, we can select Ubuntu Server (minimized), or just Ubuntu Server.

![image](https://github.com/user-attachments/assets/3b1722fe-13dc-47e4-be78-c8d382fcbd07)
#### On this screen, just leave the default settings and press enter.

![image](https://github.com/user-attachments/assets/71dfc0ed-094f-498e-9bd5-8b679d50be37)
#### On this screen, just leave the default settings and press enter.

![image](https://github.com/user-attachments/assets/97c602fb-4dc9-4efe-b94f-7330980d5ab2)
#### On this screen, just leave the default settings and press enter.

![image](https://github.com/user-attachments/assets/a60f5011-71a4-47b2-a28b-5501cf144162)
#### On this screen, just leave the default settings and press enter.

![image](https://github.com/user-attachments/assets/fc561a8b-40a6-49e8-98b4-2a3c36e022a5)
#### Enter the information needed. Make to sure to remember your Username and Password. You will need both to login.

![image](https://github.com/user-attachments/assets/9cc3bff6-468b-4028-86a6-8439a4100626)
#### Skip Ubuntu pro.

![image](https://github.com/user-attachments/assets/ec2f6a46-78f0-4596-afa0-3e3a58d41efb)
#### You can check to install openSSH now, which will prepare us for remote development later. Continute with installation and reboot the VM.


![image](https://github.com/user-attachments/assets/c62d4f6c-c22b-4c6d-8bd7-e29429db1f02)

#### Once you boot the VM again, enter your username, then press enter.

![image](https://github.com/user-attachments/assets/481b38f0-0049-4ff7-8a7e-f68c97b31af4)

#### Now enter your password, and press enter
![image](https://github.com/user-attachments/assets/2924a694-c0cd-447d-ac64-2568e70051e8)


### GUI Installation
Run:
```
sudo apt update
```

Then:
```
sudo apt install ubuntu-desktop
```











