# Introduction
For setting up your development environment, we offer two options. A Virtual Machine and dev containers that use Docker.
The dev containers are preconfigured with ROS, dependencies, and VSCode extensions for you. A Virtual Machine is a more time-consuming, but generally may be more straightforward, and a worthwhile learning process.

The main downside of using a dev container with our current setup is that they don't support GUI apps you might need for ROS (although they can be added in the future). They're also specifically made with VSCode and GitHub codespaces in mind, through PyCharm also supports the .devcontainer specification. 

The dev containers can be a one-click setup with Codespaces, but running them locally requires you to have Docker installed.