# Used Humanoid & Quadruped Robot Field Inspection Guide (2026): 48-Point Escrow & SDK2 Check

Buying a used **Unitree G1**, **Unitree R1**, **Unitree Go2**, or **Unitree B2** fails in three predictable places: wrong unit shipped, locked developer permissions (`basic_only` sold as `edu_open`), or thermal shutdown after 12 minutes of real walking.

Before releasing escrow or wiring cross-border funds, verify all specs in the **[Live TCO & 48-Pt Calculator (Hugging Face Space)](https://huggingface.co/spaces/zbr/unitree-used-tco-48pt-calculator)** ([Direct App](https://zbr-unitree-used-tco-48pt-calculator.static.hf.space/)) and run this field sequence.

---

## 1. Live Secondary Market Anchor Prices (211 Verified Models)

Source: [JiFuBao `/api/v1/robot-models`](https://robotandpet.com/api/v1/robot-models) · [English Guides](https://robotandpet.com/en/guides/) · [中文指南](https://robotandpet.com/guides/).

| Model | New MSRP (CNY) | Used Low / Median / High (CNY) | SDK Access Tier | Official SKU Guide |
|---|---:|---|---|---|
| **Unitree Go2** | `¥9,997` | `¥6,118 / ¥7,198 / ¥8,278` | `full_transfer` | [Go2 Guide](https://robotandpet.com/en/guides/model-unitree-go2.html) |
| **Unitree Go2 EDU** | `¥78,000` | `¥46,000 / ¥54,000 / ¥62,000` | `edu_open` | [Go2 Guide](https://robotandpet.com/en/guides/model-unitree-go2.html) |
| **Unitree R1** | `¥29,900` | `¥18,299 / ¥21,528 / ¥24,757` | `full_transfer` | [R1 Guide](https://robotandpet.com/en/guides/model-unitree-r1.html) |
| **Unitree G1** | `¥85,000` | `¥52,020 / ¥61,200 / ¥70,380` | `full_transfer` | [G1 Guide](https://robotandpet.com/en/guides/model-unitree-g1.html) |
| **Unitree G1 EDU** | `¥249,000` | `¥148,000 / ¥172,000 / ¥215,000` | `edu_open` | [G1 Guide](https://robotandpet.com/en/guides/model-unitree-g1.html) |
| **Unitree B2** | `¥299,000` | `¥208,250 / ¥245,000 / ¥281,750` | `full_transfer` | [B2 Guide](https://robotandpet.com/en/guides/model-unitree-b2.html) |
| **AgileX Cobot Magic (ALOHA)** | `¥128,000` | `¥78,336 / ¥92,160 / ¥105,984` | `full_transfer` | [Multi-Brand](https://robotandpet.com/en/guides/multi-brand-embodied-robot-valuation.html) |

> **Export Budget Rule**: Buyers importing from China to the US, EU, UK, Korea, or Japan should add **`+18%`** on top of domestic verified used pricing to cover export re-inspection, shock-proof crating, and **UN38.3** lithium battery documentation. For new units or 10+ bulk orders under EXW/FOB/DDP terms, request a formal quote at [GUMA Robots Wholesale](https://www.lllrobots.com/en/wholesale-quote.html).

---

## 2. Two-Stage Verification Sequence (Do Not Skip Stage 1)

### Stage 1: Real-Machine Nameplate + Handwritten Date Video (Remote Pre-Screen)
1. Ask the seller for one **unclipped, single-take video** using the rear camera.
2. Frame the factory serial nameplate (`SN`) clearly next to a **handwritten paper note showing today's date** and a buyer-chosen 4-digit code.
3. Power on in the same continuous take and run a 10-second stand-up / walk-in-place test. Reject studio photos or spliced clips.

### Stage 2: 5 Veto Gates from the 48-Point Standard (`NJ-01 ~ NJ-48`)
Full protocol: [robotandpet.com/en/guides/48-point-video-inspection.html](https://robotandpet.com/en/guides/48-point-video-inspection.html) · Local audit CLI: [`unitree-used-inspection-cli`](https://github.com/guma-robots/unitree-used-inspection-cli).

1. **Frame Symmetry (`<= 2 mm`)**: Check foot/hip laser alignment on a flat reference plane. Any bend > 2 mm is a hard veto.
2. **100% Actuator Node Online**: Confirm every CAN / EtherCAT joint motor reports cleanly with zero encoder jumps.
3. **Compute & DDS Check**: SSH into the Jetson Orin NX (`tegrastats`) and run [`unitree-cyclonedds-doctor`](https://github.com/guma-robots/unitree-cyclonedds-doctor) to verify multicast/unicast `ROS 2` topic frequency without drops.
4. **Official Cloud & App Unbinding**: Seller must unbind the unit live so your organization account can bind immediately.
5. **30-Minute Continuous Load Burn-In**: Run continuous walking, squats, or payload motion for 30 minutes and check winding temperature + battery cell voltage sag before releasing escrow.

---

## 3. When to Rent vs. Buy Used vs. Buy New
- **1–14 days (trade show / promo event)**: Rent daily (`~¥3,899/day` ref for G1) instead of eating depreciation and crating costs.
- **6+ months (VLA / RL lab)**: Buy 48-pt verified `edu_open` used hardware (~30% CAPEX savings vs. new MSRP).
- **10+ units or factory warranty SLA**: Order new hardware via [GUMA Robots (`lllrobots.com`)](https://www.lllrobots.com/en/wholesale-quote.html) and cross-check 2026 TCO at [goomrobot.com](https://goomrobot.com/).
