> [!TIP]
If you're using the provided `.devcontainer` setups, you do not need to do this. The containers are already preconfigured with all dependencies.

# Introduction
Instead of developing directly on a VM, you can use your local machine to connect and develop on your VM. The main limitation is that you cannot run GUI apps by default with this setup, but the overall development experience should be nicer.

# Setting Up SSH on your VM
On your virtual machine, you need to install the OpenSSH server:
```bash 
sudo apt update -y && \
sudo apt install -y openssh-server && \
sudo systemctl enable ssh && \\
sudo systemctl start ssh
```

Now, your VM can act as a server you can SSH into. Now, get the IP address of your machine by running:
```bash
ip addr
```

![Untitled 4](https://github.com/user-attachments/assets/c0d4f9b4-bb61-4711-a652-b1da9e511fdc)

and look for the line
```bash
<BROADCAST,MULTICAST,UP,LOWER_UP>
```

and within that section, look for 
```bash
inet 192.168.XXX.XXX
```
This is your IP address. Note that yours will be different, where `X` is any number.

>[!IMPORTANT]
If you're not using VMware, your VM might not automatically forward the IP and port to your local machine. You will need to look up a tutorial if you cannot SSH into your machine using the IP address you just found.


# Installing the VS Code Extension
Download the [remote SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) for VS Code and click the following to add the remote connection.


**remote connection symbol in the left sidebar -> `+` symbol to add a new connection -> enter ssh connection block**
![Untitled 3](https://github.com/user-attachments/assets/9be39bf8-8fe9-44b8-ae00-19979b92a3c4)

The format of the SSH command is:
```bash
ssh <username>@<IP Address>
```

After you enter the SSH command, it will ask for the password. Then, automatically set up VSCode server. After this, your connected to your VM and ready to develop remotely.

> [!NOTE]
Your extensions need to be reinstalled on the VM. They do not carry over from your local machine to your remote machine. You can see this in the extension menu when remotely connected.



