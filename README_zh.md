# Awesome Unitree Robotics（宇树机器人开源工程与论文导航） [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License](https://img.shields.io/badge/License-Apache_2.0-2563EB?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-G1_%7C_H2--X_%7C_R1_%7C_Go2_%7C_As2_%7C_B2-0F172A?style=flat-square)](#硬件安全与-sdk-权限边界)
[![Curated Entries](https://img.shields.io/badge/Curated_Resources-121_Verified_Links-0D9488?style=flat-square)](#目录)
[![Release](https://img.shields.io/badge/Index_Version-v1.1.0-10B981?style=flat-square)](https://github.com/guma-robots/awesome-unitree-robotics/releases)

> [🌎 English](README.md) | 🇨🇳 **简体中文**

面向 **Unitree Robotics 宇树全系平台（G1、H1/H1-2、H2/H2-X、R1、Go2/Go2-W、As2/As2-W、B2/B2-W/B2-Ex）** 的中立开源工程与具身智能论文导航索引，完整收录官方 SDK、仿真器、全身控制（WBC）、遥操作与模仿学习、四足 SLAM 巡检、VLA / MCP 智能体、数采质检与离线预检工具、二手设备 48 项验机基准及 2025–2026 前沿论文。

> **收录原则**：全部条目均经 HTTP 实测可访问（`200 OK`），直连原始代码仓、官方文档、数据集或公开论文预印本；硬件操控安全与权限边界见文末 [硬件安全与 SDK 权限边界](#硬件安全与-sdk-权限边界)。

---

## 目录

- [宇树官方 SDK、仿真器与固件工具](#宇树官方-sdk仿真器与固件工具)
- [仿真、全身控制（WBC）与 RL 运动控制](#仿真全身控制wbc与-rl-运动控制)
- [遥操作、动作重定向与模仿学习](#遥操作动作重定向与模仿学习)
- [四足自主导航、SLAM 与工业巡检](#四足自主导航slam-与工业巡检)
- [具身 VLA、基础模型与 MCP 智能体](#具身-vla基础模型与-mcp-智能体)
- [离线预检、数采质检与仿真工具](#离线预检数采质检与仿真工具)
- [2026 硬件采购与 48 项二手验机资源](#2026-硬件采购与-48-项二手验机资源)
- [工程展示与开源架构参考（Commercial & Open Showcases）](#工程展示与开源架构参考commercial--open-showcases)
- [精选学术论文（2025–2026）](#精选学术论文20252026)
- [硬件安全与 SDK 权限边界](#硬件安全与-sdk-权限边界)

---

## 宇树官方 SDK、仿真器与固件工具

由 [unitreerobotics](https://github.com/unitreerobotics) 官方维护的核心中间件、硬件驱动、CAD 资源与官方强化学习基线：

1. [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) — 官方 C++ CycloneDDS SDK2，覆盖 G1/H1/H2/Go2/B2 高层体育接口与底层 `rt/lowcmd` 关节控制。
2. [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) — 官方基于 `cyclonedds` 的 Python 接口，适合快速原型验证与状态订阅。
3. [unitreerobotics/unitree_sdk2_rs](https://github.com/unitreerobotics/unitree_sdk2_rs) — 官方 Rust SDK 绑定，支持低延迟 DDS 状态收发。
4. [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) — 官方 ROS 2 工作空间、CycloneDDS 网桥配置及 IDL 消息定义。
5. [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) — 经典 ROS 1 URDF/Xacro 描述包与 Gazebo 仿真定义。
6. [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) — 官方 MuJoCo 物理仿真器，直接桥接 `unitree_sdk2` DDS 话题做 Sim2Sim 零风险预演。
7. [unitreerobotics/unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) — 官方 NVIDIA Isaac Lab 多相机仿真与操作基准环境。
8. [unitreerobotics/unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) — 官方 Isaac Gym 强化学习训练与 Go2/H1/H1-2/G1 Sim2Real 部署流水线。
9. [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) — 官方 Isaac Lab RL 框架，支持多卡训练与 `deploy.yaml` 导出。
10. [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) — 官方基于 MuJoCo (`mjlab`) 的宇树人形与四足 RL 训练评测套件。
11. [unitreerobotics/unitree_model](https://github.com/unitreerobotics/unitree_model) — 官方标准 URDF、MJCF 与 USD 机器人模型文件库。
12. [unitreerobotics/unitree_cad](https://github.com/unitreerobotics/unitree_cad) — 官方机械结构 CAD（STEP/STL）与载荷支架图纸。
13. [unitreerobotics/unitree_dds_wrapper](https://github.com/unitreerobotics/unitree_dds_wrapper) — 简化 CycloneDDS 订阅/发布样板代码的轻量 C++/Python 封装。
14. [unitreerobotics/unitree_actuator_sdk](https://github.com/unitreerobotics/unitree_actuator_sdk) — 面向 GO-M8010-6 及 A1/B1 关节电机的 RS-485 底层串口驱动。
15. [unitreerobotics/unilidar_sdk2](https://github.com/unitreerobotics/unilidar_sdk2) — 宇树 4D 激光雷达 L2 官方 SDK 与 ROS 驱动（L1 见 `unilidar_sdk`）。
16. [unitreerobotics/point_lio_unilidar](https://github.com/unitreerobotics/point_lio_unilidar) — 针对宇树 L1/L2 半球激光雷达优化的 Point-LIO 惯性雷达里程计。
17. [unitreerobotics/unitree_slam](https://github.com/unitreerobotics/unitree_slam) — 官方机载 SLAM 建图与航点导航 DDS 服务接口。
18. [unitreerobotics/dfx_inspire_service](https://github.com/unitreerobotics/dfx_inspire_service) — 因时 RH56DFX 灵巧手串口转 DDS 服务（含 `dex1_1_service`、`brainco_hand_service`、`linker_hand_service`）。
19. [unitreerobotics/z1_sdk](https://github.com/unitreerobotics/z1_sdk) — 宇树 Z1 六自由度机械臂官方开发套件（配套 `z1_controller` / `z1_ros`）。
20. [unitreerobotics/unitree-app-templates](https://github.com/unitreerobotics/unitree-app-templates) — 宇树应用商店技能打包参考模板。
21. [unitreerobotics/Publications](https://github.com/unitreerobotics/Publications) — 宇树科技官方公开发表论文与技术报告索引。

---

## 仿真、全身控制（WBC）与 RL 运动控制

社区开源的物理仿真、全身动作跟踪与 Sim2Real 实机部署栈（完整 22–48 条目英文详注见 [English README](README.md#simulation-whole-body-control--rl-locomotion)）：

- **仿真与模型库**：[isaac-sim/IsaacLab](https://github.com/isaac-sim/IsaacLab) · [mujocolab/mjlab](https://github.com/mujocolab/mjlab) · [google-deepmind/mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie) · [robot-descriptions/awesome-robot-descriptions](https://github.com/robot-descriptions/awesome-robot-descriptions) · [NVlabs/ProtoMotions](https://github.com/NVlabs/ProtoMotions) · [RLinf/RLinf](https://github.com/RLinf/RLinf) · [sailab-ai/NablaEngine](https://github.com/sailab-ai/NablaEngine)
- **Isaac Lab 扩展与全身控制**：[fan-ziqi/robot_lab](https://github.com/fan-ziqi/robot_lab) · [fan-ziqi/rl_sar](https://github.com/fan-ziqi/rl_sar) · [abizovnuralem/go2_omniverse](https://github.com/abizovnuralem/go2_omniverse) · [LeCAR-Lab/ASAP](https://github.com/LeCAR-Lab/ASAP)（RSS 2025） · [LeCAR-Lab/dial-mpc](https://github.com/LeCAR-Lab/dial-mpc) · [HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking) · [TeleHuman/PBHC](https://github.com/TeleHuman/PBHC)（KungfuBot） · [GTLIDAR/ImitationLab](https://github.com/GTLIDAR/ImitationLab) · [linden713/humanoid_amp](https://github.com/linden713/humanoid_amp) · [mujocolab/g1_spinkick_example](https://github.com/mujocolab/g1_spinkick_example) · [fuyichen0725/blinkmimic](https://github.com/fuyichen0725/blinkmimic) · [Huy-Quang-Dao/instantTrack](https://github.com/Huy-Quang-Dao/instantTrack) · [nico-bohlinger/xmimic](https://github.com/nico-bohlinger/xmimic) · [VittorioPastore/m1mic-mlx](https://github.com/VittorioPastore/m1mic-mlx) · [yhx1203/parkour_mjlab](https://github.com/yhx1203/parkour_mjlab)
- **C++/MPC 部署与四足步态**：[HansZ8/RoboJuDo](https://github.com/HansZ8/RoboJuDo) · [wty-yy/unitree_cpp_deploy](https://github.com/wty-yy/unitree_cpp_deploy) · [ansh1113/humanoid-motion-planning](https://github.com/ansh1113/humanoid-motion-planning) · [Improbable-AI/walk-these-ways](https://github.com/Improbable-AI/walk-these-ways) · [Teddy-Liao/walk-these-ways-go2](https://github.com/Teddy-Liao/walk-these-ways-go2) · [elijah-waichong-chan/go2-convex-mpc](https://github.com/elijah-waichong-chan/go2-convex-mpc)

---

## 遥操作、动作重定向与模仿学习

XR 遥操作设备、多相机标定与模仿学习数据流（LeRobot / Quest 3 / Vision Pro / PICO）：

- **官方数采与标定栈**：[huggingface/lerobot](https://github.com/huggingface/lerobot) · [unitreerobotics/unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) · [unitreerobotics/xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) · [unitreerobotics/televuer](https://github.com/unitreerobotics/televuer) · [unitreerobotics/teleimager](https://github.com/unitreerobotics/teleimager) · [unitreerobotics/uni_calib](https://github.com/unitreerobotics/uni_calib) · [unitreerobotics/UniArmL1](https://github.com/unitreerobotics/UniArmL1) · [unitreerobotics/unifolm-decoupled-wbt](https://github.com/unitreerobotics/unifolm-decoupled-wbt)
- **社区遥操作、重定向与开源课程**：[YanjieZe/GMR](https://github.com/YanjieZe/GMR)（ICRA 2026） · [OpenTeleVision/TeleVision](https://github.com/OpenTeleVision/TeleVision)（CoRL 2024） · [YanjieZe/TWIST](https://github.com/YanjieZe/TWIST)（CoRL 2025） · [jiachengliu3/OpenWBC](https://github.com/jiachengliu3/OpenWBC) · [mrzuang/GRIT_teleop_deploy](https://github.com/mrzuang/GRIT_teleop_deploy) · [SpringLight-Wang/g1_teleop](https://github.com/SpringLight-Wang/g1_teleop) · [NPCLEI/KungFuAthleteBot](https://github.com/NPCLEI/KungFuAthleteBot) · [datawhalechina/every-embodied](https://github.com/datawhalechina/every-embodied)

---

## 四足自主导航、SLAM 与工业巡检

面向 Go2、As2、B2 与 B2-W 的 ROS 2 导航、WebRTC 通信与多机调度方案：

- [abizovnuralem/go2_ros2_sdk](https://github.com/abizovnuralem/go2_ros2_sdk) — 支持 Go2 AIR/PRO/EDU 的社区 ROS 2 SLAM/Nav2 SDK。
- [jizhang-cmu/autonomy_stack_go2](https://github.com/jizhang-cmu/autonomy_stack_go2) — CMU 开源的 Unitree Go2 完整自主探索导航栈。
- [deepglint/FAST_LIO_LOCALIZATION_HUMANOID](https://github.com/deepglint/FAST_LIO_LOCALIZATION_HUMANOID) · [liuyisen-bin/transformer-sru-lys](https://github.com/liuyisen-bin/transformer-sru-lys) — 面向宇树 G1 的雷达定位与 Transformer-SRU 导航栈。
- [Zhefan-Xu/isaac-go2-ros2](https://github.com/Zhefan-Xu/isaac-go2-ros2) & [HuangZihaooo/isaac-b2-ros2](https://github.com/HuangZihaooo/isaac-b2-ros2) — 基于 NVIDIA Isaac Sim + ROS 2 的 Go2 / B2 导航仿真平台。
- [LauraMQuiros/b2w-rl](https://github.com/LauraMQuiros/b2w-rl) — 宇树 B2-W 轮足复杂地形统一强化学习控制策略。
- [legion1581/unitree_webrtc_connect](https://github.com/legion1581/unitree_webrtc_connect) — 覆盖 Go2/As2/R1/G1/H2 的 Python WebRTC 驱动（配套 `legion1581/unitree_ui`）。
- [hucebot/g1pilot](https://github.com/hucebot/g1pilot) · [Adyansh04/grove-g1](https://github.com/Adyansh04/grove-g1) · [legubiao/quadruped_ros2_control](https://github.com/legubiao/quadruped_ros2_control) · [real-lsy/That-nav](https://github.com/real-lsy/That-nav) · [RCILab/RCI_quadruped_robot_navigation](https://github.com/RCILab/RCI_quadruped_robot_navigation)

---

## 具身 VLA、基础模型与 MCP 智能体

- [NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T) · [NVlabs/GR00T-WholeBodyControl](https://github.com/NVlabs/GR00T-WholeBodyControl) · [physical-superintelligence-lab/Psi0](https://github.com/physical-superintelligence-lab/Psi0)（RSS 2026） — 通用人形 VLA 基础模型与全身控制框架。
- [unitreerobotics/unifolm-vla](https://github.com/unitreerobotics/unifolm-vla) · [unitreerobotics/unitree_robotskills](https://github.com/unitreerobotics/unitree_robotskills) — 宇树官方 VLA 与 Agent 技能总线框架。
- [dimensionalOS/dimos](https://github.com/dimensionalOS/dimos) · [robotmcp/ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) · [lpigeon/unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server) · [ros-claw/unitree-mujoco-mcp](https://github.com/ros-claw/unitree-mujoco-mcp) · [HenryLiu0405/Embodied-Harness](https://github.com/HenryLiu0405/Embodied-Harness) · [datawhalechina/dive-into-embodied-ai](https://github.com/datawhalechina/dive-into-embodied-ai)

---

## 离线预检、数采质检与仿真工具

由 GUMA Robots Engineering 维护的零依赖 Python 工程预检、数采质检、CycloneDDS 诊断与仿真工具集（`Apache-2.0` / `MIT`）：

1. [guma-robots/unitree-cyclonedds-doctor](https://github.com/guma-robots/unitree-cyclonedds-doctor) — 零依赖 10 秒 ROS 2 Humble/Jazzy 与 CycloneDDS 网卡、MTU、RTPS UDP 端口及 XML 排障诊断 CLI（`MIT`）。
2. [guma-robots/unitree-used-inspection-cli](https://github.com/guma-robots/unitree-used-inspection-cli) — 零依赖 48 项（`NJ-01..NJ-48`）二手宇树与具身机器人验机校验与 JSON/Markdown/HTML5 报告 CLI（配套 [机复宝 48 项验机规范](https://robotandpet.com/guides/48-point-video-inspection.html) 与 [`zbr/used-embodied-robot-valuation-48pt-bench`](https://huggingface.co/datasets/zbr/used-embodied-robot-valuation-48pt-bench)）。
3. [guma-robots/humanoid-daq-audit](https://github.com/guma-robots/humanoid-daq-audit) — 面向 Unitree G1/H1-2/Go2、LeRobot 与 Isaac Lab 回合的零依赖离线数采质检 CLI（掉帧、关节角速度尖峰、多视角同步漂移、触觉力控异常与 HTML5 SVG 报告；配套在线工作台 [DAQ Center](https://www.lllrobots.com/daq-demo/)）。
4. [guma-robots/guma-unitree-devkit](https://github.com/guma-robots/guma-unitree-devkit) — 统一 `guma` CLI、ROS 2 Humble + CycloneDDS Docker 配方、MuJoCo G1 安全限幅与 `unitree_sdk2_python` 状态监控。
5. [guma-robots/unitree-sim2real-preflight-bench](https://github.com/guma-robots/unitree-sim2real-preflight-bench) — `cyclonedds-doctor` 网卡/MTU/UDP 诊断、CycloneDDS XML 生成及 Isaac Lab / MuJoCo / SDK2 Sim2Real 预检（配套 Hugging Face 数据集 [`zbr/unitree-sim2real-preflight-bench`](https://huggingface.co/datasets/zbr/unitree-sim2real-preflight-bench)）。
6. [guma-robots/unitree-quadruped-inspection-mission](https://github.com/guma-robots/unitree-quadruped-inspection-mission) — 面向 `B2` / `B2-Ex` / `As2-W` 的 20 Hz 工业巡检任务仿真器（含温度/气体电子围栏、安全返航与 Nav2 模板）。
7. [guma-robots/unitree-layered-semantic-map](https://github.com/guma-robots/unitree-layered-semantic-map) — 浏览器端 9 层语义地图编辑器、ROS 2 `.pgm/.yaml` 与 `.pcd` 导入、Nav2 `KeepoutFilter` 导出及多层 A* 校验。
8. [guma-robots/unitree-battery-bms-health-audit](https://github.com/guma-robots/unitree-battery-bms-health-audit) — 零依赖离线宇树 BMS 电芯压差、SOH 健康度、循环次数与 UN38.3 `<=30%` SOC 空运质检 CLI（`MIT`, `10/10` 单元测试）。
9. [guma-robots/unitree-used-robot-valuation-calc](https://github.com/guma-robots/unitree-used-robot-valuation-calc) — 零依赖 2026 宇树 `Go2 / R1 / G1 / B2 / H2` 二手残值、电池折价与租买盈亏计算器 CLI（`MIT`, `8/8` 单元测试）。
10. [guma-robots/unitree-export-compliance-checklist](https://github.com/guma-robots/unitree-export-compliance-checklist) — 零依赖宇树 `R1 / G1 / Go2 / B2 / H2` 出口合规检查（`UN38.3` / `KC` / `CE` / `FCC` / `TELEC`）与 EXW/FOB/DDP 成本估算 CLI（`MIT`, `8/8` 单元测试）。
11. [guma-robots/unitree-robot-show-roi-calculator](https://github.com/guma-robots/unitree-robot-show-roi-calculator) — 零依赖宇树 `G1 / R1 / Go2` 商演租赁回本与新机/48 项验机二手 TCO 测算 CLI（`MIT`, `8/8` 单元测试）。
12. [guma-robots/unitree-daq-lerobot-dataset-validator](https://github.com/guma-robots/unitree-daq-lerobot-dataset-validator) — 零依赖宇树 `G1 / R1 / Go2` LeRobot / HDF5 / MCAP 轨迹数采质检 CLI，校验 50 Hz 掉帧、关节限位、速度尖峰、时间戳单调性与多流同步漂移（`MIT`, `10/10` 单元测试）。
13. [guma-robots/unitree-ros2-dds-network-preflight](https://github.com/guma-robots/unitree-ros2-dds-network-preflight) — 零依赖宇树 `Go2 EDU / G1 / R1 / B2` ROS 2 CycloneDDS / FastDDS 实机网络预检 CLI，核查 NIC MTU、组播路由、RTPS 域端口、时钟漂移与 XML 网卡绑定（`MIT`, `12/12` 单元测试）。
14. [guma-robots/unitree-un383-airfreight-pack-calc](https://github.com/guma-robots/unitree-un383-airfreight-pack-calc) — 零依赖宇树 `Go2 / R1 / G1 / B2 / H2` UN38.3 `<=30% SOC` 锂电空运门限、IATA `PI965/PI966/PI967` 与木箱体积重装箱单 CLI（`MIT`, `12/12` 单元测试）。
15. [guma-robots/unitree-joint-torque-thermal-budget-sim](https://github.com/guma-robots/unitree-joint-torque-thermal-budget-sim) — 零依赖宇树 `G1 / Go2 / B2 / R1` 关节扭矩余量、电机温升、热降额窗口与 `-10C..45C` 续航估算 CLI（`MIT`, `12/12` 单元测试）。
16. [guma-robots/unitree-lidar-odometry-drift-checker](https://github.com/guma-robots/unitree-lidar-odometry-drift-checker) — 零依赖宇树 `Go2 / B2 / G1` LiDAR 里程计漂移评估 CLI，支持 `TUM / KITTI / CSV` 测算 `ATE`、`RPE`、掉帧与回环重合误差（`MIT`, `12/12` 单元测试）。
17. [guma-robots/unitree-battery-cycle-soh-estimator](https://github.com/guma-robots/unitree-battery-cycle-soh-estimator) — 零依赖宇树 `Go2 / R1 / G1 / B2` 电池循环寿命 SOH、`mV` 压差二手评级与换电窗口测算 CLI（`MIT`, `12/12` 单元测试）。
18. [guma-robots/unitree-choreography-bpm-timeline-linter](https://github.com/guma-robots/unitree-choreography-bpm-timeline-linter) — 零依赖宇树 `G1 / R1` 50 Hz 商演编舞 BPM 时间轴预检 CLI，校验拍点漂移、关节角速度/角加速度、多机站位间距与 H2 禁舞硬拦（`MIT`, `12/12` 单元测试）。
19. [guma-robots/unitree-sdk2-topic-hz-watchdog](https://github.com/guma-robots/unitree-sdk2-topic-hz-watchdog) — 零依赖宇树 `Go2 / G1 / B2 / R1` SDK2 / ROS 2 话题 `JSONL/CSV` 帧率抖动、丢包突发与控制周期超时看门狗分析 CLI（`MIT`, `12/12` 单元测试）。
20. [guma-robots/unitree-urdf-joint-limits-auditor](https://github.com/guma-robots/unitree-urdf-joint-limits-auditor) — 零依赖宇树 `Go2 / R1 / G1 / B2 / H2` 静态 URDF 质检工具，校验关节 `<limit>`、Sylvester `3x3` 惯量正定性、刚体三角不等式、碰撞尺寸与运动学树拓扑（`MIT`, `12/12` 单元测试）。
21. [guma-robots/unitree-im-teleop-latency-profiler](https://github.com/guma-robots/unitree-im-teleop-latency-profiler) — 零依赖宇树 `G1 / R1 / Go2` 遥操 JSONL/CSV 离线剖析 CLI，计算端到端 `p50/p95/p99` 延迟、丢帧率、视动同步偏移与 `50 Hz` 达标率（`MIT`, `12/12` 单元测试）。
22. [guma-robots/unitree-patrol-waypoint-geofence-verifier](https://github.com/guma-robots/unitree-patrol-waypoint-geofence-verifier) — 零依赖宇树 `Go2 / B2 / B2-W` 2D/3D 巡检航点、多边形电子围栏禁区交叉、坡度/台阶越障限值与返航电量冗余静态核验 CLI（`MIT`, `12/12` 单元测试）。
23. [guma-robots/unitree-sensor-extrinsics-tf-validator](https://github.com/guma-robots/unitree-sensor-extrinsics-tf-validator) — 零依赖宇树 `Go2 / B2 / G1 / R1` 相机-LiDAR-IMU 外参 TF 树静态校验 CLI，检测四元数归一化、`SO(3)` 正交性（`det=+1`）、安装干涉与 `base_link` 可达性（`MIT`, `12/12` 单元测试）。
24. [guma-robots/unitree-fleet-power-charging-scheduler](https://github.com/guma-robots/unitree-fleet-power-charging-scheduler) — 零依赖宇树 `Go2 / R1 / G1 / B2` 多机备电数量核算与 `16A/32A` 单回路防跳闸充电轮换排程 CLI（`MIT`, `12/12` 单元测试）。
25. [guma-robots/unitree-show-venue-rf-wifi-channel-planner](https://github.com/guma-robots/unitree-show-venue-rf-wifi-channel-planner) — 零依赖宇树 `G1 / R1 / Go2 / B2` 商演场馆 `2.4/5/6 GHz` Wi-Fi 信道冲突、`50 Hz` 丢包风险与有线/离线兜底规划 CLI（`MIT`, `12/12` 单元测试）。
26. [guma-robots/unitree-dex3-grasp-force-envelope-calc](https://github.com/guma-robots/unitree-dex3-grasp-force-envelope-calc) — 零依赖宇树 `G1 + Dex3-1` 三指灵巧手抓取力包络、库仑摩擦锥防滑余量、指节力矩与重心偏置校核 CLI（`MIT`, `12/12` 单元测试）。
27. [guma-robots/unitree-b2-go2w-patrol-battery-mission-planner](https://github.com/guma-robots/unitree-b2-go2w-patrol-battery-mission-planner) — 零依赖宇树 `B2 / B2-W / Go2-W` 巡检路线 `Wh/km` 能耗、低温电池折减、回充间隔与 `IP67` / `B2-Ex` 防爆边界规划 CLI（`MIT`, `12/12` 单元测试）。
28. [guma-robots/unitree-battery-soh-un383-shipping-auditor](https://github.com/guma-robots/unitree-battery-soh-un383-shipping-auditor) — 零依赖宇树 `G1 / R1 / H1 / Go2 / B2` 电池 SOH 分级、电芯 `delta-mV` 压差与 `IATA PI965/PI967 UN38.3` 空运合规审计 CLI（`MIT`, `12/12` 单元测试）。
29. [guma-robots/unitree-go2-edu-sdk2-ros2-preflight-checker](https://github.com/guma-robots/unitree-go2-edu-sdk2-ros2-preflight-checker) — 零依赖宇树 `Go2 EDU / G1 EDU` SDK2 版本边界、`ROS 2 CycloneDDS` 网卡/MTU、`Mid-360 / L1` 雷达子网与 48 项实验室交付前置核验 CLI（`MIT`, `12/12` 单元测试）。
30. [guma-robots/unitree-university-lab-grant-boq-estimator](https://github.com/guma-robots/unitree-university-lab-grant-boq-estimator) — 零依赖高校实验室宇树 `G1 EDU + Dex3-1` / `Go2 EDU` / `H1-2` / `UN38.3` 运费与 48 项二手替代基金 BOQ 预算核验 CLI（`MIT`, `12/12` 单元测试）。
31. [guma-robots/unitree-actuator-lidar-spare-parts-lifecycle-calc](https://github.com/guma-robots/unitree-actuator-lidar-spare-parts-lifecycle-calc) — 零依赖宇树 `G1 / R1 / Go2 / B2` 关节电机、足垫、`L1 / Mid-360` 雷达与电池备件寿命及 TCO 安全库存计算 CLI（`MIT`, `12/12` 单元测试）。
32. [guma-robots/unitree-apac-eu-import-compliance-customs-checker](https://github.com/guma-robots/unitree-apac-eu-import-compliance-customs-checker) — 零依赖宇树亚太/欧美跨境清关合规核验 CLI：`CE / UKCA / FCC / KC / PSE / TELEC / IMDA / RCM`、`UN38.3`、`IP67` vs `B2-Ex` 与 48 项发前视频验机（`MIT`, `12/12` 单元测试）。
33. [guma-robots/unitree-flight-case-shipping-weight-battery-packer](https://github.com/guma-robots/unitree-flight-case-shipping-weight-battery-packer) — 零依赖宇树 `G1 / R1 / H1-2 / Go2 / B2` 航空箱体积重、CBM、`UN3480 / UN3481` 锂电分箱与 `<= 30% SoC` CAO 打包核验 CLI（`MIT`, `12/12` 单元测试）。
34. [guma-robots/unitree-b2-thermal-lidar-payload-power-budget-calc](https://github.com/guma-robots/unitree-b2-thermal-lidar-payload-power-budget-calc) — 零依赖宇树 `B2 / B2-W / Go2-W` 双光热成像+Mid-360 顶载重量、CoG、`24V/48V` 辅电功耗与 `IP67` / `B2-Ex` 防爆准入核验 CLI（`MIT`, `12/12` 单元测试）。
35. [guma-robots/unitree-rent-vs-buy-used-roi-breakeven-calc](https://github.com/guma-robots/unitree-rent-vs-buy-used-roi-breakeven-calc) — 零依赖宇树租赁 vs 买新机 vs 48 项二手盈亏平衡与利用率敏感度计算 CLI（含 `H2` 禁商演与 `IP67/Ex` 门禁，`MIT`, `12/12` 单元测试）。
36. [guma-robots/unitree-fleet-charging-breaker-power-planner](https://github.com/guma-robots/unitree-fleet-charging-breaker-power-planner) — 零依赖宇树多机 `110V/230V 16A/32A` 断路器负载规划、错峰波次排程、`10-15 min` 散热间隔与 48 项充电器/BMS 验机 CLI（`MIT`, `12/12` 单元测试）。

---

## 2026 硬件采购与 48 项二手验机资源

- **[GoomRobot](https://goomrobot.com/)** — 宇树全系整机采购、**二手宇树设备 48 项硬件验机清单**（关节间隙、电池循环、DDS/SDK2 授权核验）与部署指南。
- **[机复宝 JiFuBao (robotandpet.com)](https://robotandpet.com/)**（[中文指南](https://robotandpet.com/guides/) · [English Guides](https://robotandpet.com/en/guides/) · [48 项视频验机指南](https://robotandpet.com/guides/48-point-video-inspection.html) · [开源验机 CLI (`unitree-used-inspection-cli`)](https://github.com/guma-robots/unitree-used-inspection-cli)）— 独立具身智能机器人二手流转与全球跨境交易平台（覆盖 `212` 款机型 / `111+` 品牌），提供实机铭牌+手写日期视频核验、SDK 过户分级与 48 项（`NJ-01~NJ-48`）官方验机报告。
- **[Hugging Face 开源基准库：`zbr/unitree-sim2real-preflight-bench`](https://huggingface.co/datasets/zbr/unitree-sim2real-preflight-bench)** · **[`zbr/unitree-2026-tco-roi-benchmark`](https://huggingface.co/datasets/zbr/unitree-2026-tco-roi-benchmark)** · **[`zbr/humanoid-stage-choreography-bench`](https://huggingface.co/datasets/zbr/humanoid-stage-choreography-bench)** · **[`zbr/used-embodied-robot-valuation-48pt-bench`](https://huggingface.co/datasets/zbr/used-embodied-robot-valuation-48pt-bench)** · **[`zbr/used-vs-new-embodied-robot-tco-2026`](https://huggingface.co/datasets/zbr/used-vs-new-embodied-robot-tco-2026)** · **[在线互动 Space：`zbr/unitree-used-tco-48pt-calculator`](https://huggingface.co/spaces/zbr/unitree-used-tco-48pt-calculator)** — 开源 Sim2Real 预检、2026 TCO/ROI、50 Hz 商演编排、212 款二手估值数据集与在线 48 项验机算账计算器。
- **[2026 宇树机器人选型采购与工程问答中心（`lllrobots.com/guides/`）](https://www.lllrobots.com/guides/)**（[English Hub `/en/guides/`](https://www.lllrobots.com/en/guides/)）— 覆盖报价 TCO、商演租赁、防爆巡检、DAQ 数采、ROS 2/SDK2 排错、48 项二手验机 8 大赛道结构化问答。
- **免登录在线交互工作台与开发者门户**：**[GUMA GitHub.io 开发者实战站](https://guma-robots.github.io/)**（CycloneDDS 排障生成与 48 项验机速查） · **[Robots Studio](https://www.lllrobots.com/studio-demo/)**（L0–L6 空间探索） · **[Motion Studio](https://www.lllrobots.com/motion-demo/)**（8 场景全身编排） · **[DAQ Center](https://www.lllrobots.com/daq-demo/)**（遥操数采与数据质检台）。

---

## 工程展示与开源架构参考（Commercial & Open Showcases）

- [guma-robots/guma-robots-studio](https://github.com/guma-robots/guma-robots-studio) — L0–L6 分层语义记忆、32 项无遥控语音/交互技能架构规范与 `tools/validate_semantic_map.py` 开源校验 CLI（免登录 **Robots Studio** 3D 沙盒演示：[lllrobots.com/studio-demo/](https://www.lllrobots.com/studio-demo/)）。
- [guma-robots/guma-motion-studio](https://github.com/guma-robots/guma-motion-studio) — 面向 Unitree G1 机群的多场景 `perf_program/v1` 编排规范、50 Hz 全身实时防抖架构与 `tools/audit_seam_continuity.py` 开源接缝连续性审计 CLI（在线 **Motion Studio** 3D 控台演示：[lllrobots.com/motion-demo/](https://www.lllrobots.com/motion-demo/)）。

---

## 精选学术论文（2025–2026）

20 篇公开 arXiv 前沿研究（含 2026 年 12 月最新 10 篇新增预印本）见 [English README · Selected Research Papers](README.md#selected-research-papers-20252026)。

---

## 硬件安全与 SDK 权限边界

- **先仿真后真机**：向实体电机下发 `rt/lowcmd` 前，务必先在 `unitree_mujoco` 或 `unitree_sim_isaaclab` 通过全部全流程测试。
- **龙门架与物理急停**：人形机器人（G1 / H1 / H2 / R1）实机测试必须配合承重龙门架保护与手边有线物理急停开关。
- **SDK2 版本边界**：采购或二开前核对官方授权档位——消费级 `Go2 AIR/PRO` 与 `As2 AIR/PRO` 不开放完整官方底层 `unitree_sdk2` 二开接口，科研开发需选用 `EDU`/开发授权版。
- **防爆场景边界**：油气化工区部署 `B2-Ex` 前须核验官方防爆合格证与适用防爆区域等级。
