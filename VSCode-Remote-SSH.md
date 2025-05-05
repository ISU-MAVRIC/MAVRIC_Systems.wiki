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

and look for the line
```bash
ens160
```

and within that section, look for 
```bash
inet 192.168.XX.XXX
```
This is your IP address. Note that yours will be different, where `X` is any number.

>[!IMPORTANT]
If you're not using VMware, your VM might not automatically forward the IP and port to your local machine. You will need to look up a tutorial if you cannot SSH into your machine using the IP address you just found.


# Installing the VS Code Extension
Download the [remote SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) for VS Code.

