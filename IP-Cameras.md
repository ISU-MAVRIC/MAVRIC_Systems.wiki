# Overview

The MAVRIC rover utilizes a comprehensive camera system for navigation, hazard detection, and scientific operations. The system includes multiple cameras accessible via RTSP streams and web interfaces.

# Camera Network Configuration

The MAVRIC camera system operates on a dedicated network with the following IP assignments:

Mast Camera: 192.168.1.64

Right Hazard Camera: 192.168.1.65

Left Hazard Camera: 192.168.1.66

Swab Camera: 192.168.1.67

Luminometer Camera: 192.168.1.68

# Camera Connectivity

### Verify Network Connectivity

Before attempting to access the cameras, verify they are connected to the network by pining each camera:

`ping 192.168.1.64`
`ping 192.168.1.65`
`ping 192.168.1.66`
`ping 192.168.1.67`
`ping 192.168.1.68`

A successful ping response indicates the camera is online and accessible.

### Access Camera Web Interfaces

Each camera provides a web interface for configuration and monitoring. Access them using the links:

`http://192.168.1.64`
`http://192.168.1.65`
`http://192.168.1.66`
`http://192.168.1.67`
`http://192.168.1.68`

### Login Credentials
Username: `admin`
Password: `mavric`

### Setup Video Pipeline on Linux

Open a terminal on your Linux machine and load the v412loopback module:

`sudo modprobe v412loopback`

You should be prompted to enter a password: `mavric`

### View the camera stream using FFmpeg and VLC:


`ffmpeg -rtsp_transport tcp -i rtsp://admin:mavric@192.168.1.65:8554/out.h265 \
    -f rawvideo -pix_fmt yuv420p - | vlc --demux rawvideo \
    --rawvid-fps 25 --rawvid-width 1920 --rawvid-height 1080 --rawvid-chroma I420 -`

Replace the IP address (192.168.1.65) with the desired camera's IP as needed.

`rtsp://admin:mavric@[CAMERA_IP]:8554/out.h265`



