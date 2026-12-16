# Europe & North America Embodied Robot Procurement Guide 2026: New Wholesale vs. 48-Point Inspected Used Units

**Executive Summary for EU & North American Engineering Leads:** Sourcing humanoid and quadruped robots from China in 2026—whether brand-new wholesale fleets (**Unitree R1 / G1 / Go2 / B2**) or 48-point warehouse-inspected pre-owned multi-brand units (**Unitree, AgiBot, DEEP Robotics, EngineAI, AgileX, Booster**)—requires aligning **Incoterms (EXW / FOB / DDP)**, **UN38.3 lithium battery air/sea compliance**, **CE / FCC hardware documentation boundaries**, and **SDK2 access verification (`edu_open` vs `basic_only`)** before any purchase order is issued.

- **Pre-Owned Valuation, 48-Point Inspection & Global Export Re-Inspection**: [https://robotandpet.com/en/guides/](https://robotandpet.com/en/guides/) (`https://robotandpet.com/`)
- **New Unitree Wholesale, EXW/FOB/DDP Export & Fleet Engineering Delivery**: [https://www.lllrobots.com/en/wholesale-quote.html](https://www.lllrobots.com/en/wholesale-quote.html)
- **Interactive 2026 Buy-vs-Rent TCO Calculator**: [https://goomrobot.com/](https://goomrobot.com/)
- **Open 220-Row Multilingual Benchmark Dataset (EN / ZH / KO / JA / DE / ES)**: [https://huggingface.co/datasets/zbr/used-vs-new-embodied-robot-tco-2026](https://huggingface.co/datasets/zbr/used-vs-new-embodied-robot-tco-2026)

---

## 1. New Wholesale vs. 48-Point Inspected Used TCO Matrix (EU / US Buyers)

| Model | Morphology | New MSRP Ref (CNY / USD) | Used Median Ref (CNY) | SDK2 Access Tier | Recommended EU/US Buyer Path |
|---|---|---:|---:|---|---|
| **Unitree R1** | Compact Humanoid | ¥29,900 (~$4,900) | ¥21,528 | `full_transfer` | New wholesale fleet (`10–100+` units) for events, STEM & retail demos |
| **Unitree G1 (Basic)** | Compact Humanoid | ¥85,000 (~$16,000) | ¥62,000 | `full_transfer` (High-level) | Showroom demos & non-RL interactive deployments |
| **Unitree G1 EDU** | Developer Humanoid | ¥249,000 | ¥172,000 | `edu_open` (`rt/lowcmd` + Orin NX) | University RL, `unitree_lerobot`, Isaac Lab Sim2Real labs |
| **Unitree Go2 EDU** | Lab Quadruped | ¥78,000 | ¥54,000 | `edu_open` | ROS 2 Humble SLAM, autonomy coursework, multi-sensor rigs |
| **Unitree B2 / B2-W** | Industrial Quadruped | ¥299,000+ (~$48,000) | ¥245,000 (B2) | `full_transfer` / `edu_open` | 40 kg industrial substation, tunnel & refinery patrol (`B2-Ex` per Ex certs) |
| **DEEP Robotics X30 / Lynx M20** | Industrial Quadruped / Wheel-Legged | ¥250,000 / ¥128,000 | ¥180,000 / ¥92,160 | `full_transfer` | All-weather plant patrol, GPS-denied underground inspection |
| **AgiBot Lingxi X2 / Expedition A2** | Compact / Full Humanoid | ¥98,000 / ¥168,000 | ¥70,560 / ¥120,960 | `full_transfer` | Embodied HRI, bilingual showroom & multi-modal research |
| **AgileX Cobot Magic (ALOHA)** | Wheeled Dual-Arm | ¥128,000 (~$19,800) | ¥92,160 | `full_transfer` | High-throughput bimanual VLA data collection (`LeRobot`, `openpi`) |

> **Export Compliance & +18% Re-Inspection Buffer:** International buyers importing used units from China via JiFuBao (`robotandpet.com`) should budget **`+18%`** over domestic CNY used prices for Stage 2 export re-inspection, shock-proof flight-case crating, UN38.3 lithium battery transport documentation, and commercial export clearance ([Global Export Guide](https://robotandpet.com/en/guides/global-export-and-ddp-trade.html)).

---

## 2. EU & North America Compliance Checklist (CE / FCC / UN38.3 / Incoterms)

1. **UN38.3 Lithium Battery & Dangerous Goods Prep**: High-capacity quadruped and humanoid packs require UN38.3 test summaries, MSDS, and certified dangerous-goods outer packaging for air freight; sea/rail DDP reduces unit freight cost on bulk `10–100+` orders.
2. **CE Machinery / EMC & FCC Coordination**: Confirm exact model certificate scope and nameplate alignment before commercial deployment in Germany/EU (`CE`) or the United States (`FCC`). For hazardous-zone industrial plants (`Unitree B2-Ex`), verify official explosion-proof zone certificates prior to site entry.
3. **Incoterms Selection**:
   - **EXW / FOB (Shanghai / Shenzhen / Ningbo)**: Best for European or US system integrators with existing freight forwarders.
   - **DDP (Door-to-Door Duty Paid)**: Best for universities and enterprise buyers needing landed-cost predictability across customs brokerage and import VAT/duties.

---

## 3. Mandatory 48-Point Pre-Shipment Verification (Used Units)

Before escrow release on any pre-owned shipment bound for Europe or North America, verify all 7 engineering dimensions ([48-Point Inspection Standard](https://robotandpet.com/en/guides/48-point-video-inspection.html)):

1. **Mechanical Symmetry (`NJ-01 ~ NJ-07`)**: Laser-level frame symmetry `<= 2 mm` (`veto`), intact factory tamper-evident seals (`veto`), footpad/tire remaining life `>= 50%`.
2. **Actuators & CAN/EtherCAT (`NJ-08 ~ NJ-15`)**: 100% online joint driver verification (`veto`), zero-point calibration, harmonic reducer backlash audit.
3. **Compute & E-Stop (`NJ-16 ~ NJ-22`)**: Authentic Jetson Orin NX compute verification, wired E-stop cutoff response, thermal throttling check.
4. **Sensors & LiDAR (`NJ-23 ~ NJ-29`)**: 4D LiDAR L1 / 3D point-cloud stability, IMU drift, stereo depth calibration.
5. **Battery Health (`NJ-30 ~ NJ-35`)**: BMS State of Health (SOH), cycle count, cell voltage balance, zero swelling (`veto`).
6. **Cloud Unbind & SDK2 (`NJ-36 ~ NJ-41`)**: Uncut video proof of factory cloud/App unbinding (`veto`), confirmed `edu_open` or `full_transfer` tier, Error Log extraction.
7. **30-Min Burn-In & Data Sanitization (`NJ-42 ~ NJ-48`)**: 5-cycle stand/crouch reset (`veto`), 10–15° slope & rated payload run, **30-minute continuous burn-in (`veto`)**, complete buyer data wipe & tamper-evident QR seal (`veto`).

---

## 4. Safety & Sim2Real Preflight Requirements

- Always validate custom `rt/lowcmd` locomotion or manipulation policies in **`unitree_mujoco`** or **`Isaac Lab`** prior to live hardware testing.
- Always operate bipedal humanoids under a **load-rated overhead gantry** with a **wired hardware emergency stop (E-stop)** within immediate reach.
- For automated 48-point JSON/Markdown inspection verification, run [`guma-robots/unitree-used-inspection-cli`](https://github.com/guma-robots/unitree-used-inspection-cli).
