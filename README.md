<div align="center">

# Jude Antony

**CS Engineer (AI & ML) | Applied AI, Automation, Backend Systems & Computer Vision**

I build practical AI workflows, distributed backend infrastructure, and computer vision systems.

[![Email](https://img.shields.io/badge/Email-judealiju%40gmail.com-1E293B?style=flat-square&logo=gmail&logoColor=white)](mailto:judealiju@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jude%20Antony-1E293B?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jude-antony-ab0903312/)
![Location](https://img.shields.io/badge/Location-Vellore%2C%20India-1E293B?style=flat-square)

</div>

---

### 👋 About Me

I'm a Computer Science & Engineering student specializing in **AI & ML** at **Vellore Institute of Technology (VIT), Vellore**. I enjoy working across the stack, whether that means writing a C++ compiler, wiring up distributed FastAPI services, or building offline OCR and computer vision tools that solve messy real-world problems.

- **What I work on:** Applied AI & automation pipelines, backend & distributed systems, and ML / computer vision
- **How I build:** Practical, testable software built around real workflows like emails, scanned documents, multi-device jobs, and video streams
- **Open to:** Software Engineering, Applied AI, Backend, and ML/CV roles or internships
- **Contact:** [judealiju@gmail.com](mailto:judealiju@gmail.com)

---

### 🧭 What I Build

| Focus Area | Typical Work |
| :--- | :--- |
| **Applied AI & Automation** | Zero-shot NLP email triage, offline OCR table extraction, automated B2B and document workflows |
| **Backend & Distributed Systems** | FastAPI services, multi-node job orchestration over ZeroTier VPNs, Redis, PostgreSQL, SQLite (WAL), Docker |
| **ML, Computer Vision & Systems** | Tabular ensembles (XGBoost, LightGBM, CatBoost), YOLO & OpenCV pipelines, C++17 compilers, memory simulators |

---

### 🛠️ Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B17-1E293B?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1E293B?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1E293B?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=flat-square&logo=javascript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-1E293B?style=flat-square&logo=gnubash&logoColor=white)

**Applied AI, ML & Computer Vision**  
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-1E293B?style=flat-square&logo=huggingface&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1E293B?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-1E293B?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1E293B?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-1E293B?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-1E293B?style=flat-square&logo=scipy&logoColor=white)
`XGBoost` `LightGBM` `CatBoost` `Ultralytics YOLO` `PaddleOCR` `Optuna`

**Backend, Data & Infrastructure**  
![FastAPI](https://img.shields.io/badge/FastAPI-1E293B?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E293B?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-1E293B?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite%20(WAL)-1E293B?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1E293B?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1E293B?style=flat-square&logo=linux&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1E293B?style=flat-square&logo=githubactions&logoColor=white)
`ZeroTier` `Playwright` `aiohttp`

**Frontend, Desktop & Tooling**  
![React](https://img.shields.io/badge/React%2018-1E293B?style=flat-square&logo=react&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-1E293B?style=flat-square&logo=electron&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-1E293B?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-1E293B?style=flat-square&logo=tailwindcss&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-1E293B?style=flat-square&logo=pytest&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-1E293B?style=flat-square&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-1E293B?style=flat-square&logo=git&logoColor=white)

---

### 🚀 Selected Projects

#### 1. Distributed Task-Orchestration System
> Multi-device master/worker orchestration for cross-OS data pipelines.
- Built a central **FastAPI** control plane coordinating Windows, macOS, and Linux workers over a **ZeroTier** private mesh VPN, paired with a web dashboard for job control.
- Added worker heartbeats, exponential back-off retries, dead-letter queues, YAML pipeline manifests, and automated remote worker startup over **SSH/Paramiko**.
- **Stack:** `Python` `FastAPI` `ZeroTier` `Redis` `PostgreSQL` `Docker` `YAML` `pytest`

#### 2. Warehouse Video Intelligence & Telemetry Platform
> Real-time object tracking and hazard scoring for loading-bay camera feeds.
- Built a **FastAPI** backend powered by **Ultralytics YOLO** and **OpenCV** to compute object velocity and acceleration (`v_x`, `v_y`, `a_y`) alongside composite temporal risk scores.
- Paired it with a **React 18 + TypeScript** dashboard rendering 60 FPS HTML5 Canvas trajectory overlays, bounding boxes, and timestamped hazard alerts.
- **Stack:** `Python` `FastAPI` `Ultralytics YOLO` `OpenCV` `React 18` `TypeScript` `SQLite`

#### 3. VectorAlpha: Financial DSL & Optimizing C++17 Compiler
> Custom financial language compiler and multi-engine backtesting suite.
- Wrote `valphac` in **C++17** with a custom lexer, recursive-descent parser, AST intermediate representation, constant folding, and C++ code generation.
- Tested 13 quantitative strategies across three runtimes (naive Python, vectorized NumPy/Pandas, and compiled C++) using 23 Python unit tests and 57 compiler regression checks to verify exact trade-for-trade parity.
- **Stack:** `C++17` `Python` `CMake` `GCC` `NumPy` `pandas`

<details>
<summary><strong>More Projects (ML, Data, Security & Systems)</strong></summary>

<br>

- **BioContext (Applied Materials SEMICON India Hackathon):** Wafer pattern alignment localizing 10x-shrunk crops inside repetitive DRAM layouts using Difference-of-Gaussians filtering and contextual re-ranking (`Python`, `OpenCV`, `SciPy`, `NumPy`).
- **Business Entity Resolution Pipeline (Amazon ML Challenge):** Offline record linkage using TF-IDF blocking, 55 alignment features, and a 5-fold GroupKFold ensemble (`XGBoost`, `LightGBM`, `CatBoost`, `scikit-learn`).
- **Adaptive Page Prefetching Simulator:** Trace-driven virtual memory simulator comparing 15+ policies including LinUCB contextual bandits and an online NumPy Neural Delta prefetcher, verified by 291 `pytest` tests (`Python 3.12`, `NumPy`, `pytest`).
- **Congressional & Insider Trading Intelligence Platform:** Parallelized ETL over SEC EDGAR Form 4, Senate EFD, and House PTR PDFs with fractional differentiation, a 3-state HMM regime model, and walk-forward backtesting (`XGBoost`, `CatBoost`, `Optuna`, `SQLite`).
- **Lead Intelligence System:** Async B2B scraping across 15 directories (`Playwright`, `aiohttp`, `libphonenumber`, `pypdf`) writing to concurrent **SQLite (WAL)** databases with multi-machine merge consolidation.
- **Auditer:** Non-destructive web vulnerability scanner covering 17 security checks, Shodan/CVE lookups, WAF/secret detection, and CVSS risk reporting (`Python`, `Docker`, `Shodan API`).
- **AegisRWA:** DeFi oracle and liquidity pool risk simulator using Isolation Forest anomaly detection and **Solidity** invariant hooks (`Python`, `FastAPI`, `React`, `Solidity`, `Web3.py`).

</details>

---

### 🎓 Education

- **Computer Science & Engineering (Specialization in AI & ML)**, Vellore Institute of Technology (VIT), Vellore

---

### 📬 Get in Touch

Feel free to reach out at **[judealiju@gmail.com](mailto:judealiju@gmail.com)** for roles, internships, or collaborations.
