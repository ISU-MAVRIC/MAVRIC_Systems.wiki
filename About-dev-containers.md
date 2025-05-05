# Introduction
Dev containers use Docker and the dev container specification to create quick and consistent development environments. In this case, it supplies the ROS installation, environment, VScode extensions, and all dependencies to run MAVRIC's code. When using dev containers, you have two options: Codespaces and local dev containers.

## [Codespaces](Using-Codespaces)
These are a cloud-based solution that's easier to start, but has more limitations and poor performance compared to running locally.

## [Local dev containers](Using-dev-containers-locally)
These require Docker on your device and will have better performance with more capabilities. Because we're using VS Code to handle building each Docker container for us, it doesn't require any more knowledge than using Codespaces, but may require extra caution.