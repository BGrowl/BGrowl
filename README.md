<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./banner.svg" />
    <img src="./banner.svg" width="100%" alt="BGrowl — Robotics, Reinforcement Learning & World Models" />
  </picture>
</p>

<p align="center">
  <a href="mailto:bgrowlyuki@gmail.com">
    <img src="https://img.shields.io/badge/Email-bgrowlyuki%40gmail.com-2563eb?style=flat-square&logo=gmail&logoColor=white" alt="Email bgrowlyuki@gmail.com" />
  </a>
  <img src="https://img.shields.io/badge/BEng-SUSTech-0f172a?style=flat-square" alt="BEng @ SUSTech" />
  <img src="https://img.shields.io/badge/Incoming_MSc-NUS-ea580c?style=flat-square" alt="Incoming MSc @ NUS" />
  <a href="https://github.com/HappyFox001/CleanJepa/pulls?q=is%3Apr+author%3ABGrowl">
    <img src="https://img.shields.io/badge/Open_Source-CleanJepa_Contributor-10b981?style=flat-square&logo=github&logoColor=white" alt="CleanJepa Contributor" />
  </a>
</p>

---

### About

BEng candidate at **Southern University of Science and Technology (SUSTech)** and incoming master's student at the **National University of Singapore (NUS)**.

I work across the full stack of embodied systems — bridging real-time embedded control, physical hardware & sensing, and modern PyTorch reinforcement learning / latent world models.

- **World Models & Representation Learning** — JEPA architectures, latent-space MPC planning (`H-JEPA`, `PlayWM`, `CEM`/`MPPI`), and representation health diagnostics.
- **Robotics, Control & Sensing** — STM32 cascaded feedback control, IMU fusion, edge vision (`CanMV K230`), biosignal processing (`PPG`), and 3D-printable mechanisms.
- **Systems & Developer Tooling** — Pure-PyTorch performance engineering (`torch.compile`, VRAM-bounded chunking), reproducible test suites, and practical automation / agent skills.

---

### Open-Source Contributions

| Repository | Contribution | Scope |
|---|---|---|
| **[HappyFox001/CleanJepa](https://github.com/HappyFox001/CleanJepa)** | [`#227`](https://github.com/HappyFox001/CleanJepa/pull/227) · `max_batch` differentiable chunking & CUDA `compile_rollout` for `HierarchicalPlanner` & `PlayWMPlanner` | PyTorch / Planning / Perf |
| **[HappyFox001/CleanJepa](https://github.com/HappyFox001/CleanJepa)** | [`#229`](https://github.com/HappyFox001/CleanJepa/pull/229) · Real image-folder, video & HDF5 trajectory evaluation with `action_stats` and `--held-out` provenance in `eval_health.py` | Representation Eval / Data |
| **[HappyFox001/CleanJepa](https://github.com/HappyFox001/CleanJepa)** | [`#230`](https://github.com/HappyFox001/CleanJepa/pull/230) · Resilient macOS MPS CI gate handling hosted runner queue cancellations cleanly | CI / GitHub Actions |

---

### Selected Projects

#### Robotics, Hardware & Sensing

| Project | Overview | Stack |
|---|---|---|
| **[STM32F767-balance-car](https://github.com/BGrowl/STM32F767-balance-car)** | Two-wheeled self-balancing robot with MPU6050 attitude estimation, cascaded PD/PI control, Bluetooth ramp traversal, and K230 vision-guided ball pushing. | `C` · `STM32F7` · `CanMV K230` · `PID` |
| **[ultrasonic-six-claw](https://github.com/BGrowl/ultrasonic-six-claw)** | Open-hardware 3D-printable, single-pushrod six-claw linkage mechanism for an ultrasonic transducer array, with SolidWorks, STEP, and STL files. | `SolidWorks` · `STEP` · `3D Printing` |
| **[ST_Project](https://github.com/BGrowl/ST_Project)** | MAX30102 fingertip PPG peripheral circulation monitor featuring real-time HR, short-term HRV, perfusion index, 4-state signal quality gating, PyQt6 GUI, and an IEEE paper. | `Arduino` · `PyQt6` · `PPG` · `LaTeX` |

#### AI Tooling & Automation

| Project | Overview | Stack |
|---|---|---|
| **[patchlock-skill](https://github.com/BGrowl/patchlock-skill)** | Agent Skill for localized real-photo edits with background registration, masked compositing, and pixel-scope verification. | `Python` · `Agent Skill` · `CV` |
| **[kaquan-bijia](https://github.com/BGrowl/kaquan-bijia)** | SKU-level cross-merchant price comparison static site ([live demo](https://kaquan-bijia.surge.sh/)) with direct product deep-links, zero-dependency Python backend, and 6-hourly GitHub Actions refreshes. | `Python` · `JavaScript` · `Actions` |
| **[zuche-hitch-board](https://github.com/BGrowl/zuche-hitch-board)** | Car-rental hitch-ride board combining automated scraping, vehicle-tier scoring, a filterable single-page dashboard, and WeChat alerts *(showcase only)*. | `Python` · `HTML/JS` · `Automation` |

---

### Tech Stack

| Area | Tools & Frameworks |
|---|---|
| **ML & Robotics** | `PyTorch` · `Python` · `C / C++` · `STM32 HAL` · `Arduino` · `Linux` |
| **Sensing & Hardware** | `MPU6050` · `CanMV K230` · `MAX30102 / PPG` · `SolidWorks` · `PyQt6` |
| **Engineering** | `Git` · `GitHub Actions` · `pytest` · `ruff` · `JavaScript` · `LaTeX` |

---

<p align="center">
  <sub>Open to research collaborations and discussions on robotics, RL, and world models — reach me at <a href="mailto:bgrowlyuki@gmail.com">bgrowlyuki@gmail.com</a>.</sub>
</p>
