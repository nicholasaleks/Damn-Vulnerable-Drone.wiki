This guide covers common installation and runtime issues, along with solutions, to help you get the Damn Vulnerable Drone (DVD) simulator running smoothly.

## Installation & Setup Issues

<details>

<summary>Docker Networking / APT Repository Access</summary>

During installation, you may encounter errors fetching packages (e.g. apt-get update failing inside Docker). This usually indicates a networking issue with Docker. The fix is often straightforward: restart the Docker service on the host. Restarting Docker resets the network interface, allowing containers to reach out to apt repositories normally. Ensure Docker is running and your internet connection is stable. If behind a proxy or VPN, configure Docker’s networking accordingly.

</details>

<details>

<summary>Port Conflicts on Startup</summary>

DVD uses certain ports (e.g. 8000 for the web console, 3000 for services, 554 for RTSP video, etc.). If the simulator’s web interface isn’t accessible or a container fails to start, check the Docker logs – an error about binding to port 8000/3000 suggests another application on the host is using that port. To resolve this, either stop the conflicting service or modify the port in DVD’s docker-compose.yaml to an unused port and rebuild. The simplest solution is to free up the default ports on your host while running DVD. Ensuring no host services listen on 8000 or 3000 (and other DVD ports) will allow the DVD web UI to come up without issues.

</details>

## Simulator Performance Issues (Lag or Slow Simulation)

If the simulator is extremely slow or the “Initial Boot” button in the DVD web console stays disabled (never becoming clickable to launch the drone), it usually indicates Gazebo (the 3D simulator) failed to fully start. This often happens due to insufficient graphics support:

<details>

<summary>GPU / 3D Acceleration</summary>

Gazebo uses 3D rendering; without proper GPU access, it may crash with errors like “Unable to initialize rendering” or “GLX context not created”. In a VM, you must enable 3D acceleration and GPU passthrough to give the container access to a GPU. Make sure the host machine has up-to-date graphics drivers and that the VM’s settings allow OpenGL. DVD’s documentation emphasizes a dedicated GPU with at least 2 GB VRAM (4 GB+ recommended) and OpenGL 3.0+ support. Running the simulator on an older laptop with a weak or unsupported GPU (for example, older ThinkPad models) will likely fail to render the 3D environment, preventing the drone from booting.

</details>

<details>

<summary>Symptoms and Logs</summary>

When this issue occurs, Gazebo may crash silently or output errors. The DVD web console remains stuck waiting for a ready signal that never comes. Check the simulator container’s logs for lines mentioning OpenGL or Ogre (the graphics engine). If you see messages about failing to create a rendering context, it’s a strong sign of graphics issues. Gazebo’s own documentation notes that running inside a virtual machine can cause OpenGL errors; you might need to disable certain graphics features or force software rendering if GPU passthrough isn’t working
[gazebosim.org](https://gazebosim.org/docs/latest/troubleshooting/#:~:text=If%20you%20still%20run%20into,you%20can%20try%20disabling%20DRI)
 (though performance will degrade).

</details>


Troubleshooting QGround Control Issues

https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/Running-QGround-Control-from-Apple-Silicon-(arm64)-hosts