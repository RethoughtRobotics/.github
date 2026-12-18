# Rethought Robotics

**No robot left behind.**

![ROS2 Jazzy](https://img.shields.io/badge/ROS2_Jazzy-compatible-brightgreen?logo=ros&logoColor=white)
![ROS2 Kilted](https://img.shields.io/badge/ROS2_Kilted-compatible-brightgreen?logo=ros&logoColor=white)
![ROS2 Lyrical](https://img.shields.io/badge/ROS2_Lyrical-compatible-brightgreen?logo=ros&logoColor=white)
[![Docs](https://img.shields.io/badge/docs-RethoughtRobotics.github.io-blue)](https://RethoughtRobotics.github.io)

![Rethought Robotics ROS 2 Bridge Overview](overview.png)

Modern ROS 2 bridges, SDKs, MuJoCo simulation, VR and kinesthetic teleoperation, and continual imitation learning for Rethink Robotics **Baxter** and **Sawyer**. Everything runs on your workstation over Docker and Zenoh with **no changes to the robot required**.

---

## Repositories

### ROS 2 Bridges (Docker + Zenoh)

| Repository | Description |
| :--- | :--- |
| [baxter-zenoh](https://github.com/RethoughtRobotics/baxter-zenoh) | Single-container ROS 1 to ROS 2 Zenoh bridge for Baxter (`baxter_start`) |
| [sawyer_zenoh](https://github.com/RethoughtRobotics/sawyer_zenoh) | Single-container ROS 1 to ROS 2 Zenoh bridge for Sawyer (`sawyer_start`) |
| [ros1_bridge](https://github.com/RethoughtRobotics/ros1_bridge) | Custom ROS 1 / ROS 2 bridge with Baxter and Sawyer message definitions |

### Robot SDKs, Control & Simulation

| Repository | Description |
| :--- | :--- |
| [BaxterSDK](https://github.com/RethoughtRobotics/BaxterSDK) | Full ROS 2 SDK for Baxter: `baxter_interface`, `ros2_control`, MoveIt 2, MuJoCo sim, differential IK, VR & kinesthetic teleop, and unified bringup |
| [SawyerSDK](https://github.com/RethoughtRobotics/SawyerSDK) | Full ROS 2 SDK for Sawyer: `intera_interface`, `ros2_control`, MoveIt 2, MuJoCo sim, differential IK, VR & kinesthetic teleop, and unified bringup |
| [libsurvive_ros2](https://github.com/RethoughtRobotics/libsurvive_ros2) | Steam-free Lighthouse 1.0 / 2.0 VR controller driver for ROS 2 |

### Imitation Learning & Tooling

| Repository | Description |
| :--- | :--- |
| [RethoughtAI](https://github.com/RethoughtRobotics/RethoughtAI) | End-to-end data recording, LeRobot v3 export, live continual training GUI, and remote GPU policy serving (single-arm & bimanual `relative6d`) |
| [lerobot](https://github.com/RethoughtRobotics/lerobot) | RethoughtRobotics LeRobot fork with Multi-Task DiT, DINOv3 vision recipes, and fork-safe video decoding |
| [RethoughtRobotics.github.io](https://github.com/RethoughtRobotics/RethoughtRobotics.github.io) | Documentation portal and guides |

---

## Quick Start (Baxter)

```bash
# 1. Start the ROS 2 Zenoh bridge (after one-time setup in baxter-zenoh)
baxter_start

# 2. Launch robot bringup (kinesthetic cuff teaching + policy execution + cameras)
baxter_env
ros2 launch baxter_bringup robot.launch.py
# Add vr:=true for Vive VR teleoperation

# 3. Record demonstrations, train live, and deploy policies
cd RethoughtAI
scripts/live_train
```

Looking for Sawyer? Use [sawyer_zenoh](https://github.com/RethoughtRobotics/sawyer_zenoh) (`sawyer_start`) and [SawyerSDK](https://github.com/RethoughtRobotics/SawyerSDK) (`ros2 launch sawyer_bringup robot.launch.py`).

---

## Documentation

Full installation, calibration, simulation, teleoperation, and policy training guides are published at [RethoughtRobotics.github.io](https://RethoughtRobotics.github.io).
