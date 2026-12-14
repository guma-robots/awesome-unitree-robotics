# Awesome Unitree Robotics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License](https://img.shields.io/badge/License-Apache_2.0-2563EB?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-G1_%7C_H2--X_%7C_R1_%7C_Go2_%7C_As2_%7C_B2-0F172A?style=flat-square)](#hardware-safety--sdk-access)
[![Curated Entries](https://img.shields.io/badge/Curated_Resources-80_Verified_Links-0D9488?style=flat-square)](#contents)

> 🌎 **English** | [🇨🇳 简体中文](README_zh.md)

A curated, vendor-neutral engineering index of official SDKs, simulation environments, whole-body control (WBC), teleoperation & imitation learning stacks, quadruped inspection/SLAM frameworks, VLA/MCP agents, preflight validators, and peer-reviewed / arXiv research for **Unitree Robotics** platforms (**G1, H1/H1-2, H2/H2-X, R1, Go2/Go2-W, As2/As2-W, B2/B2-W/B2-Ex**).

> **Maintenance Standard**: Every link in this index is HTTP-verified and points to primary repositories, official documentation, or published preprints. Safety-critical hardware notes are summarized under [Hardware Safety & SDK Access](#hardware-safety--sdk-access).

---

## Contents

- [Official Unitree SDKs, Simulators & Firmware Tools](#official-unitree-sdks-simulators--firmware-tools)
- [Simulation, Whole-Body Control & RL Locomotion](#simulation-whole-body-control--rl-locomotion)
- [Teleoperation, Retargeting & Imitation Learning](#teleoperation-retargeting--imitation-learning)
- [Quadruped Autonomy, SLAM & Industrial Inspection](#quadruped-autonomy-slam--industrial-inspection)
- [Embodied VLA, Foundation Models & MCP Agents](#embodied-vla-foundation-models--mcp-agents)
- [Preflight & Simulation Tools](#preflight--simulation-tools)
- [Commercial & Open Showcases](#commercial--open-showcases)
- [Selected Research Papers (2025–2026)](#selected-research-papers-20252026)
- [Hardware Safety & SDK Access](#hardware-safety--sdk-access)

---

## Official Unitree SDKs, Simulators & Firmware Tools

Core middleware, hardware drivers, CAD assets, and official reinforcement-learning baselines maintained by [unitreerobotics](https://github.com/unitreerobotics).

1. [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) — Official C++ CycloneDDS SDK v2 for high-level sport clients and low-level `rt/lowcmd` joint control on G1, H1/H2, Go2, and B2.
2. [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) — Official Python bindings over `cyclonedds` for rapid prototyping and telemetry inspection on Unitree SDK2 robots.
3. [unitreerobotics/unitree_sdk2_rs](https://github.com/unitreerobotics/unitree_sdk2_rs) — Official Rust SDK bindings for low-latency Unitree DDS state and command topics.
4. [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) — Official ROS 2 workspace, CycloneDDS bridge configuration, and message IDL definitions for Go2, B2, G1, and H1.
5. [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) — Classic ROS 1 URDF/Xacro packages and Gazebo simulation definitions across legacy and current Unitree platforms.
6. [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) — Official MuJoCo physics simulator bridged directly to `unitree_sdk2` DDS topics for zero-risk Sim2Sim policy checks.
7. [unitreerobotics/unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) — Official NVIDIA Isaac Lab simulation environments, multi-camera rigs, and manipulation benchmarks for Unitree robots.
8. [unitreerobotics/unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) — Official Isaac Gym RL training and Sim2Real deployment pipeline for Go2, H1, H1-2, and G1 locomotion.
9. [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) — Official Isaac Lab RL framework supporting modern GPU-accelerated training and `deploy.yaml` export.
10. [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) — Official MuJoCo-based RL training and evaluation suite (`mjlab`) for Unitree humanoids and quadrupeds.
11. [unitreerobotics/unitree_model](https://github.com/unitreerobotics/unitree_model) — Canonical URDF, MJCF, and USD robot meshes across Unitree humanoid and quadruped lineups.
12. [unitreerobotics/unitree_cad](https://github.com/unitreerobotics/unitree_cad) — Official mechanical CAD STEP/STL mounts and payload bracket drawings.
13. [unitreerobotics/unitree_dds_wrapper](https://github.com/unitreerobotics/unitree_dds_wrapper) — Lightweight C++/Python wrapper simplifying CycloneDDS subscriber/publisher boilerplate.
14. [unitreerobotics/unitree_actuator_sdk](https://github.com/unitreerobotics/unitree_actuator_sdk) — Low-level RS-485 serial driver for standalone GO-M8010-6 and A1/B1 joint actuators.
15. [unitreerobotics/unilidar_sdk2](https://github.com/unitreerobotics/unilidar_sdk2) — Official SDK and ROS driver for the Unitree 4D LiDAR L2 (`unilidar_sdk` remains available for L1).
16. [unitreerobotics/point_lio_unilidar](https://github.com/unitreerobotics/point_lio_unilidar) — Point-LIO inertial-LiDAR odometry tuned for Unitree L1/L2 hemisphere LiDAR sensors.
17. [unitreerobotics/unitree_slam](https://github.com/unitreerobotics/unitree_slam) — Official DDS service interface for onboard Unitree SLAM mapping and waypoint navigation.
18. [unitreerobotics/dfx_inspire_service](https://github.com/unitreerobotics/dfx_inspire_service) — Serial-to-DDS bridge controller for Inspire RH56DFX dexterous hands (`dex1_1_service`, `brainco_hand_service`, and `linker_hand_service` cover Dex1-1, Revo2, and Linker hands).
19. [unitreerobotics/z1_sdk](https://github.com/unitreerobotics/z1_sdk) — Official manipulation SDK and controller (`z1_controller` / `z1_ros`) for the Unitree Z1 6-DoF robotic arm.
20. [unitreerobotics/unitree-app-templates](https://github.com/unitreerobotics/unitree-app-templates) — Reference templates for packaging onboard Unitree App Store skills.
21. [unitreerobotics/Publications](https://github.com/unitreerobotics/Publications) — Official repository indexing Unitree Robotics research papers and technical notes.

---

## Simulation, Whole-Body Control & RL Locomotion

Open-source physics simulators, whole-body motion trackers, and Sim2Real policy deployment stacks built by the global robotics community.

22. [isaac-sim/IsaacLab](https://github.com/isaac-sim/IsaacLab) — Unified NVIDIA GPU-accelerated simulation and RL framework powering Unitree G1, H1/H2, and Go2/B2 training pipelines.
23. [google-deepmind/mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie) — Curated MuJoCo MJCF model library including verified Unitree G1, H1, and Go2 dynamic models.
24. [RLinf/RLinf](https://github.com/RLinf/RLinf) — Scalable distributed reinforcement learning infrastructure for embodied agents and legged locomotion.
25. [LeCAR-Lab/ASAP](https://github.com/LeCAR-Lab/ASAP) — *[RSS 2025]* Aligning simulation and real-world physics via delta-action models for agile Unitree G1 whole-body skills.
26. [HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking) — Whole-body reference motion tracking stack bridging simulation policies to physical humanoid deployment.
27. [TeleHuman/PBHC](https://github.com/TeleHuman/PBHC) — *KungfuBot*: physics-based humanoid whole-body control for highly dynamic Unitree G1 skills.
28. [linden713/humanoid_amp](https://github.com/linden713/humanoid_amp) — Adversarial Motion Priors (AMP) implementation in NVIDIA Isaac Lab tailored for the Unitree G1.
29. [mujocolab/g1_spinkick_example](https://github.com/mujocolab/g1_spinkick_example) — Minimal `mjlab` training tutorial demonstrating high-impulse spinning kicks on the Unitree G1.
30. [fuyichen0725/blinkmimic](https://github.com/fuyichen0725/blinkmimic) — Rapid single-GPU whole-body motion tracking pipeline for the Unitree G1.
31. [Huy-Quang-Dao/instantTrack](https://github.com/Huy-Quang-Dao/instantTrack) — Fast whole-body motion-tracking RL training framework benchmarked on Unitree G1.
32. [nico-bohlinger/xmimic](https://github.com/nico-bohlinger/xmimic) — World-model-accelerated whole-body motion tracker supporting single-minute Unitree G1 training runs.
33. [VittorioPastore/m1mic-mlx](https://github.com/VittorioPastore/m1mic-mlx) — Apple Silicon (MLX + CPU MuJoCo) training experiment for Unitree G1 whole-body motion tracking.
34. [yhx1203/parkour_mjlab](https://github.com/yhx1203/parkour_mjlab) — `mjlab` RL codebase for perceptive parkour on Unitree G1 and Go2.
35. [sailab-ai/NablaEngine](https://github.com/sailab-ai/NablaEngine) — Differentiable GPU physics engine in JAX providing exact simulation gradients for Unitree G1 control.
36. [HansZ8/RoboJuDo](https://github.com/HansZ8/RoboJuDo) — Plug-and-play C++/Python policy deployment runtime supporting Unitree G1 and Go2.
37. [wty-yy/unitree_cpp_deploy](https://github.com/wty-yy/unitree_cpp_deploy) — Clean C++ ONNX/TensorRT inference deployment template matching policies trained in `unitree_rl_lab`.
38. [ansh1113/humanoid-motion-planning](https://github.com/ansh1113/humanoid-motion-planning) — ZMP preview control and A* footstep planning for Unitree G1 in MuJoCo.
39. [Improbable-AI/walk-these-ways](https://github.com/Improbable-AI/walk-these-ways) — Classic multi-gait Sim2Real locomotion benchmark, paired with [Teddy-Liao/walk-these-ways-go2](https://github.com/Teddy-Liao/walk-these-ways-go2) for Unitree Go2.
40. [elijah-waichong-chan/go2-convex-mpc](https://github.com/elijah-waichong-chan/go2-convex-mpc) — Model-based convex MPC locomotion controller implemented in MuJoCo for Unitree Go2.

---

## Teleoperation, Retargeting & Imitation Learning

XR teleoperation rigs, multi-camera calibration servers, and dataset pipelines (`LeRobot`, Quest 3, Apple Vision Pro, VR).

41. [huggingface/lerobot](https://github.com/huggingface/lerobot) — Hugging Face end-to-end robotics dataset and policy training library (ACT, Diffusion Policy, VLA).
42. [unitreerobotics/unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) — Official Unitree integration with LeRobot supporting G1 EDU, R1-7A, H1-2, and dexterous hands.
43. [unitreerobotics/xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) — Official WebXR teleoperation stack for Apple Vision Pro, Meta Quest 3, and PICO devices on Unitree humanoids.
44. [unitreerobotics/televuer](https://github.com/unitreerobotics/televuer) — Official XR stereo vision and hand/controller tracking bridge used by `xr_teleoperate`.
45. [unitreerobotics/teleimager](https://github.com/unitreerobotics/teleimager) — Official low-latency multi-camera capture server (UVC, RealSense, V4L2, GStreamer) for data collection.
46. [unitreerobotics/uni_calib](https://github.com/unitreerobotics/uni_calib) — Official multi-camera intrinsic and hand-eye calibration utility for Unitree manipulation rigs.
47. [unitreerobotics/UniArmL1](https://github.com/unitreerobotics/UniArmL1) — Lightweight robotic arm teleoperation and recording framework feeding directly into `unitree_lerobot`.
48. [unitreerobotics/unifolm-decoupled-wbt](https://github.com/unitreerobotics/unifolm-decoupled-wbt) — Decoupled 29-DoF whole-body teleoperation pipeline for the Unitree G1.
49. [OpenTeleVision/TeleVision](https://github.com/OpenTeleVision/TeleVision) — *[CoRL 2024]* Immersive stereo-visual teleoperation framework for bimanual humanoid data collection.
50. [YanjieZe/TWIST](https://github.com/YanjieZe/TWIST) — *[CoRL 2025]* Teleoperated whole-body imitation system bridging human motion capture to agile G1/H1 execution.
51. [jiachengliu3/OpenWBC](https://github.com/jiachengliu3/OpenWBC) — VR-based whole-body VLA teleoperation and synchronized data collection system for Unitree G1.
52. [mrzuang/GRIT_teleop_deploy](https://github.com/mrzuang/GRIT_teleop_deploy) — Unitree G1 deployment stack for whole-body motion-tracking teleoperation.
53. [SpringLight-Wang/g1_teleop](https://github.com/SpringLight-Wang/g1_teleop) — Lightweight Nintendo Joy-Con upper-body teleoperation demo for Unitree G1 arms and hands.
54. [NPCLEI/KungFuAthleteBot](https://github.com/NPCLEI/KungFuAthleteBot) — Dynamic martial-arts retargeted motion dataset (848 clips) benchmarked for humanoid whole-body policies.

---

## Quadruped Autonomy, SLAM & Industrial Inspection

ROS 2 navigation stacks, WebRTC bridges, LiDAR localization, and multi-robot autonomy for Go2, As2, B2, and B2-W.

55. [abizovnuralem/go2_ros2_sdk](https://github.com/abizovnuralem/go2_ros2_sdk) — Widely adopted unofficial ROS 2 SDK enabling SLAM and Nav2 on consumer Go2 AIR/PRO as well as EDU models.
56. [jizhang-cmu/autonomy_stack_go2](https://github.com/jizhang-cmu/autonomy_stack_go2) — CMU Robotics full autonomy exploration and route-planning stack built for Unitree Go2.
57. [deepglint/FAST_LIO_LOCALIZATION_HUMANOID](https://github.com/deepglint/FAST_LIO_LOCALIZATION_HUMANOID) — LiDAR-inertial localization package adapted for Unitree G1 humanoid deployments.
58. [Zhefan-Xu/isaac-go2-ros2](https://github.com/Zhefan-Xu/isaac-go2-ros2) — NVIDIA Isaac Sim + ROS 2 autonomous navigation and exploration testbed for Unitree Go2.
59. [HuangZihaooo/isaac-b2-ros2](https://github.com/HuangZihaooo/isaac-b2-ros2) — Isaac Sim + ROS 2 Humble simulation environment for the heavy-duty Unitree B2 quadruped.
60. [LauraMQuiros/b2w-rl](https://github.com/LauraMQuiros/b2w-rl) — Unified wheeled-legged reinforcement learning policy for Unitree B2-W rough-terrain traversal.
61. [legion1581/unitree_webrtc_connect](https://github.com/legion1581/unitree_webrtc_connect) — Python WebRTC driver supporting Go2, As2, R1, G1, and H2 telemetry and video streams (`legion1581/unitree_ui` provides a web dashboard).
62. [hucebot/g1pilot](https://github.com/hucebot/g1pilot) — ROS 2 control, kinematics, and teleop integration package for the Unitree G1.
63. [Adyansh04/grove-g1](https://github.com/Adyansh04/grove-g1) — ROS 2 Jazzy autonomy stack developed on `unitree_mujoco` for Unitree G1 navigation.
64. [legubiao/quadruped_ros2_control](https://github.com/legubiao/quadruped_ros2_control) — `ros2_control` hardware-interface architecture supporting Sim2Real transfer on quadrupeds.
65. [real-lsy/That-nav](https://github.com/real-lsy/That-nav) — 3D ROS 2 navigation stack built for wheeled-legged Unitree Go2-W with Livox MID-360 LiDAR.
66. [RCILab/RCI_quadruped_robot_navigation](https://github.com/RCILab/RCI_quadruped_robot_navigation) — Multi-robot Open-RMF integration combining RL locomotion with Nav2 fleet scheduling.

---

## Embodied VLA, Foundation Models & MCP Agents

Vision-Language-Action models, robot skill buses, and Model Context Protocol (MCP) tool servers.

67. [NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T) — NVIDIA foundation model for generalist humanoid manipulation and fine-tuning on Unitree G1 / H1 datasets.
68. [NVlabs/GR00T-WholeBodyControl](https://github.com/NVlabs/GR00T-WholeBodyControl) — NVIDIA Research decoupled whole-body RL/teleop controller for humanoid loco-manipulation.
69. [unitreerobotics/unifolm-vla](https://github.com/unitreerobotics/unifolm-vla) — Official Unitree Vision-Language-Action model alongside `unifolm-world-model-action` and `unifolm-wla`.
70. [unitreerobotics/unitree_robotskills](https://github.com/unitreerobotics/unitree_robotskills) — Official robot skill framework connecting agent planners to Unitree G1-D, R1-D, and G1-EDU actions.
71. [dimensionalOS/dimos](https://github.com/dimensionalOS/dimos) — Agentic physical-space operating system supporting natural-language tasking on Unitree humanoids and quadrupeds.
72. [lpigeon/unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server) — Model Context Protocol (MCP) server exposing Unitree Go2 locomotion and camera tools to LLM clients.
73. [ros-claw/unitree-mujoco-mcp](https://github.com/ros-claw/unitree-mujoco-mcp) — MCP server wrapping `unitree_mujoco` simulation runs across G1, Go2, H1, B2, A2, and R1 models.
74. [HenryLiu0405/Embodied-Harness](https://github.com/HenryLiu0405/Embodied-Harness) — VLM-driven planning and visual grounding harness built on Unitree G1.

---

## Preflight & Simulation Tools

Zero-dependency offline diagnostics, CycloneDDS network checks, semantic map validators, and mission simulators curated by GUMA Robots Engineering (`Apache-2.0`).

75. [guma-robots/guma-unitree-devkit](https://github.com/guma-robots/guma-unitree-devkit) — Unified Python CLI, ROS 2 Humble + CycloneDDS Docker recipe, MuJoCo G1 guard, and `unitree_sdk2_python` state monitor for Unitree G1, H2-X, R1, Go2, As2-W, and B2-Ex.
76. [guma-robots/unitree-sim2real-preflight-bench](https://github.com/guma-robots/unitree-sim2real-preflight-bench) — `cyclonedds-doctor` host NIC/MTU/UDP diagnostics, CycloneDDS XML generator, and Isaac Lab / MuJoCo / SDK2 Sim2Real preflight checks.
77. [guma-robots/unitree-quadruped-inspection-mission](https://github.com/guma-robots/unitree-quadruped-inspection-mission) — 20 Hz quadruped patrol mission simulator (`B2` / `B2-Ex` / `As2-W`) with thermal/4-gas geofence rules, safe return-to-home, and Nav2 YAML/JSON templates.
78. [guma-robots/unitree-layered-semantic-map](https://github.com/guma-robots/unitree-layered-semantic-map) — Browser-based 9-layer semantic map editor, `.pgm/.yaml` & `.pcd` importer, Nav2 `KeepoutFilter` / `FollowWaypoints` exporter, and multi-floor A* validator.

---

## Commercial & Open Showcases

Reference architecture repositories and interactive browser sandboxes demonstrating full-stack deployment patterns.

79. [guma-robots/guma-robots-studio](https://github.com/guma-robots/guma-robots-studio) — Open specification for `L0–L6` layered semantic memory, 32-skill zero-teleop HRI dispatch, and the standalone `tools/validate_semantic_map.py` CLI (interactive 3D sandbox available at [lllrobots.com/studio-demo/](https://www.lllrobots.com/studio-demo/)).
80. [guma-robots/guma-motion-studio](https://github.com/guma-robots/guma-motion-studio) — Multi-scenario `perf_program/v1` choreography specification, 50 Hz whole-body stabilization reference, and standalone `tools/audit_seam_continuity.py` CLI for Unitree G1 fleets (live 3D console at [lllrobots.com/motion-demo/](https://www.lllrobots.com/motion-demo/)).

---

## Selected Research Papers (2025–2026)

Verified arXiv preprints validating Unitree G1, Go2, H1, and B2 hardware or simulation benchmarks:

- **Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Humanoid Whole-Body Tracking via Dual-Space Jacobian Transformers** (2026) — [arXiv:2612.05294](https://arxiv.org/abs/2612.05294v2)
- **Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2** (2026) — [arXiv:2612.11790](https://arxiv.org/abs/2612.11790v1)
- **Identification of a Physics-Based Electrical Power Consumption Model for the Unitree G1 Humanoid Arm** (2026) — [arXiv:2606.15915](https://arxiv.org/abs/2606.15915v1)
- **What Matters in Humanoid General Motion Tracking? An Empirical Study** (2026) — [arXiv:2607.19903](https://arxiv.org/abs/2607.19903v1)
- **FRoM-W1: Towards General Humanoid Whole-Body Control with Language Instructions** (2026) — [arXiv:2601.12799](https://arxiv.org/abs/2601.12799v1) · [Code](https://github.com/OpenMOSS/FRoM-W1)
- **Kine2Go: Kinematic Dataset for the Unitree Go2 Robot with Diverse Gaits and Motions** (2026) — [arXiv:2606.14433](https://arxiv.org/abs/2606.14433v1)
- **SHOES: Sim-to-Real Hardware-Adaptation via On-Policy Expansion of Skills for Legged Robots** (2026) — [arXiv:2610.16457](https://arxiv.org/abs/2610.16457v1)
- **TrajBooster: Boosting Humanoid Whole-Body Manipulation via Trajectory-Centric Learning** (2025) — [arXiv:2509.11839](https://arxiv.org/abs/2509.11839v3)
- **Whole-Body Inverse Dynamics MPC for Legged Loco-Manipulation** (2025) — [arXiv:2511.19709](https://arxiv.org/abs/2511.19709v1)
- **Subterra: An Open-Source Validated Benchmark for GNSS-Denied Tunnel Navigation** (2026) — [arXiv:2611.38817](https://arxiv.org/abs/2611.38817v2)

---

## Hardware Safety & SDK Access

- **Sim-First Validation**: Always validate new policies in `unitree_mujoco` or `unitree_sim_isaaclab` before flashing or streaming `rt/lowcmd` commands to physical actuators.
- **Overhead Gantry & Wired E-Stop**: Use a load-rated overhead gantry when testing humanoid RL policies (`G1`, `H1`, `H2`, `R1`) and keep a wired hardware emergency stop within physical reach.
- **SDK2 Tier Boundaries**: Verify hardware edition before purchasing or deploying low-level DDS stacks — consumer `Go2 AIR/PRO` and `As2 AIR/PRO` units restrict official low-level `unitree_sdk2` access compared to `EDU` / developer editions.
- **Hazardous Environments**: For industrial `B2-Ex` deployments in oil, gas, or chemical zones, verify official Ex certification scope and temperature/gas ratings prior to mission planning.

---

## Contributing

Contributions of verified repositories, reproducible benchmarks, and peer-reviewed papers for Unitree hardware are welcome via issues or pull requests in this repository. Please include the primary URL, target robot platform(s), license, and a one-line engineering summary.
