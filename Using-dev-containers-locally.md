# Prerequisites
First, download the VS Code [Dev Containers](https://marketplace.visualstudio.com/items/?itemName=ms-vscode-remote.remote-containers) plugin
and ensure you have a Docker engine and CLI installed. 

## Windows
If you're on Windows, you can use [Docker Desktop](https://www.docker.com/products/docker-desktop/) with [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) as your backend.

## MacOS
If you're on Mac, you can also use [Docker Desktop](https://www.docker.com/products/docker-desktop/), but it's recommended you use an alternative Docker engine, such as [OrbStack](https://orbstack.dev/) or [colima](https://github.com/abiosoft/colima) for better performance.

# Installing Containers Extention
To launch the containers in VScode, use the following extentions:
```text
"ms-vscode-remote.remote-containers",
"ms-azuretools.vscode-containers"
```

# Launching the Container
Now open the MAVRIC_Systems repository at the root directory. You should see the `.devcontainer` folder.

Now press `cmd + shift + p`, and type `reopen in Container`, press `enter`.

Select the `ROS 2 Foxy Development` container, then wait for the container to successfully build.
