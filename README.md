<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/robotics.svg">
  <img width="100%" alt="Parallel PrimeU simulations and G1 badminton, 13 motion capture views, and 37 RoboCybo household tasks" src="./assets/robotics-rally.svg">
</picture>

I'm **ZhiQiang Liu**, a student at Tianjin University. I work on robot learning, motion capture and teleoperation. The clips above show G1 badminton rallies, 3D body and hand tracking, and trials of 37 household tasks across 13 RoboCybo scenes.

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-17568C?style=flat-square&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-283C59?style=flat-square&logo=ros&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-B63E27?style=flat-square&logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-466C16?style=flat-square&logo=nvidia&logoColor=white)

## Open source

[![Newton Contributor](https://img.shields.io/badge/Newton-Contributor-087E73?style=flat-square&logo=github&logoColor=white)](https://github.com/newton-physics/newton/commits/main/?author=Lzqlzq123123)
[![PR #6020 merged](https://img.shields.io/badge/PR%20%236020-Merged-8250DF?style=flat-square)](https://github.com/newton-physics/newton/pull/6020)

**[Newton · SolverSteel](https://github.com/newton-physics/newton/pull/6020)**

In my test case, one joint moved at **1.0 m/s** despite a **0.25 m/s** limit. A different joint with no speed limit had taken both available constraint slots. I [fixed the allocation logic](https://github.com/newton-physics/newton/commit/61e14c45f213b9df917696f59f1c02a7b82c6669) and added regression tests for infinite and NaN limits on CPU and GPU.

## Selected projects

| Project | What it does |
| :--- | :--- |
| [PrimeU motion retargeting](https://github.com/Lzqlzq123123/prime_ros2_ws) | Maps waist and hand tracker motion to robot arm joint targets using ROS 2 and Lighthouse tracking. |
| [DeepCybo ROS bridge](https://github.com/Lzqlzq123123/deepcybo_ros_bridge) | Converts 20-dimensional body targets into smooth joint trajectories at 100 Hz using Ruckig and live joint feedback. |
| [Robot navigation in IR-SIM](https://github.com/Lzqlzq123123/ir-sim-workspace) | Trains PPO policies for path planning and vehicle control, with rewards for progress, alignment and staying on course. |
