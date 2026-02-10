# frcobot_ros2

Fairino FR5 V6.0 ROS2 control package (fork of [FAIR-INNOVATION/frcobot_ros2](https://github.com/FAIR-INNOVATION/frcobot_ros2)).

## Setup

- **Robot**: Fairino FR5 V6.0 (Controller V3.8.36-QX, Web V3.8.6)
- **Robot IP**: 192.168.58.2
- **ROS2**: Jazzy (Ubuntu 24.04)
- **SDK version**: V3.8.6 (commit `3bad0ab`)

## Build

```bash
source /opt/ros/jazzy/setup.bash
colcon build
source ~/ros2_ws/install/setup.bash
```

## Usage

### Real Robot

1. Ensure `fairino5_v6_robot.ros2_control.xacro` uses the real hardware plugin:
   ```xml
   <plugin>fairino_hardware/FairinoHardwareInterface</plugin>
   ```

2. Launch MoveIt2:
   ```bash
   ros2 launch fairino5_v6_moveit2_config demo.launch.py
   ```

### Simulation (Mock)

1. Switch to mock plugin in `fairino5_v6_robot.ros2_control.xacro`:
   ```xml
   <plugin>mock_components/GenericSystem</plugin>
   ```

2. Rebuild and launch:
   ```bash
   colcon build --packages-select fairino5_v6_moveit2_config
   ros2 launch fairino5_v6_moveit2_config demo.launch.py
   ```

### Unity Integration

ROS2-Unity communication via [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector).

1. Clone ROS-TCP-Endpoint (ROS2 branch) into workspace:
   ```bash
   cd ~/ros2_ws/src
   git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git ros_tcp_endpoint
   colcon build --packages-select ros_tcp_endpoint
   ```

2. Launch TCP endpoint:
   ```bash
   ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0
   ```

3. Unity side:
   - Install ROS-TCP-Connector package
   - ROS Settings: set ROS IP to WSL2 IP (`hostname -I | awk '{print $1}'`), port `10000`
   - Import FR5 URDF from `fairino_description/urdf/fairino5_v6.urdf` with meshes
   - Subscribe to `/joint_states` for digital twin visualization
   - Publish to `/fairino5_controller/joint_trajectory` for joint control

## Hardware Interface

Uses **MoveJ** (point-to-point motion) instead of ServoJ for joint commands:

- The trajectory controller interpolates the planned path
- When joint commands stop changing (settle detection, 100ms), a single blocking MoveJ is sent
- The robot controller handles smooth interpolation internally
- Avoids real-time communication issues with synchronous XMLRPC over WSL2

## Key Files

| File | Description |
|------|-------------|
| `fairino_hardware/src/fairino_hardware_interface.cpp` | Hardware interface (MoveJ settle-detect) |
| `fairino5_v6_moveit2_config/config/fairino5_v6_robot.ros2_control.xacro` | Hardware plugin selection (real/mock) |
| `fairino5_v6_moveit2_config/config/joint_limits.yaml` | Joint velocity/acceleration limits |
| `fairino_description/urdf/fairino5_v6.urdf` | Robot URDF |

## Original README

> This is the ROS2 API project of Fairino robot (software version must be greater than V3.7.1).
> API_description.md lists all API functions.
> Tutorial: https://fair-documentation.readthedocs.io/en/latest/ROSGuide/index.html#frcobot-ros2
