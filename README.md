# Robotiq 2F-140 Custom Description for ROS 2

## Overview

This repository provides a parametric URDF/xacro description of a Robotiq 2F-140 parallel gripper for ROS 2 (Humble).  
The model is intended for visualization, kinematic integration, and motion planning applications within ROS 2-based robotic systems.

The package includes:

- A fully parametric xacro-based URDF model  
- Custom STL meshes for base and fingers  
- A standalone RViz visualization launch file  
- A preconfigured RViz environment  

The description is suitable for integration with industrial manipulators (e.g., UR-series robots) and for use in MoveIt-based motion planning pipelines.

---

## Package Structure

```text
robotiq_2f_140_custom_description/
├── CMakeLists.txt
├── package.xml
├── launch/
│   └── view_robotiq_2f_140_custom.launch.py
├── meshes/
│   ├── base.stl
│   ├── finger_left.stl
│   └── finger_right.stl
├── rviz/
│   └── default.rviz
└── urdf/
    └── robotiq_2f_140_custom.urdf.xacro
```

---

## System Requirements

- ROS 2 Humble  
- xacro  
- robot_state_publisher  
- joint_state_publisher_gui  
- rviz2  

The package uses `ament_cmake` as build system.

---

## Build Instructions

Clone or place the repository inside a ROS 2 workspace:

```bash
cd ~/ros2_ws/src
git clone <repository_url>
```

Build the package:

```bash
cd ~/ros2_ws
colcon build --packages-select robotiq_2f_140_custom_description
source install/setup.bash
```

---

## Standalone Visualization

The gripper can be visualized independently in RViz using:

```bash
ros2 launch robotiq_2f_140_custom_description view_robotiq_2f_140_custom.launch.py
```

This launch file:

- Processes the xacro description  
- Publishes the robot model through `robot_state_publisher`  
- Starts `joint_state_publisher_gui`  
- Opens RViz with a predefined configuration  

The finger displacement can be interactively controlled through the GUI slider.

---

## Model Description

### Links

- `robotiq_2f_140_base_link`
- `robotiq_2f_140_left_finger_link`
- `robotiq_2f_140_right_finger_link`

### Joints

- `robotiq_2f_140_left_finger_joint` (prismatic, active)  
- `robotiq_2f_140_right_finger_joint` (prismatic, mimic)  

The right finger joint mirrors the motion of the left finger joint via a mimic relationship, ensuring symmetric closure.

Joint limits are defined as:

- Lower bound: 0.0 m (fully open)  
- Upper bound: configurable stroke (default: 0.07 m)  

---

## Xacro Parameters

The model exposes the following parameters:

- `stroke` (default: 0.07)  
  Maximum finger travel in meters.

- `mesh_scale` (default: 0.001)  
  Scaling factor applied to STL meshes (e.g., conversion from millimeters to meters).

- `use_collision` (default: true)  
  Enables or disables collision geometry.

Example usage:

```bash
xacro robotiq_2f_140_custom.urdf.xacro stroke:=0.05
```

---

## Integration

This package is designed to be:

- Embedded within larger robot descriptions (e.g., UR5e + gripper assemblies)  
- Integrated into MoveIt 2 configurations  
- Extended with transmissions and controllers for simulation or hardware interfaces  

The parametric structure facilitates reuse in modular robotic architectures.

---

## License

This project is released under the Apache License 2.0.

