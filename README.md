<p align="center"><img src="assets/banner.svg" alt="Abdullah Bin Masaud - Computer Engineer" width="100%"></p>

<p align="center">
  <a href="https://abdullah-bin-masaud.github.io"><img src="https://img.shields.io/badge/Portfolio-Visit_website-8b5cf6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio website"></a>
  <a href="https://www.linkedin.com/in/abdullah-bin-masaud-59677335b/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:abdullahmasaud10@gmail.com"><img src="https://img.shields.io/badge/Email-Hire_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-Junior_Engineering_Roles-16a34a?style=for-the-badge" alt="Open to junior engineering roles">
</p>

## `> about`

```yaml
engineer:   Abdullah Bin Masaud
degree:     BSc Computer Engineering, COMSATS University Islamabad (2026)
focus:      [Edge AI & Computer Vision, RISC-V & Digital Design, Embedded & IoT (STM32, ESP32), LLM apps]
experience: [ML Intern @ Arch Technologies, Data Science Intern @ CodeAlpha]
available:  Pakistan or Remote
```

## `> flagship` [VisionAid](https://github.com/abdullah-bin-masaud/VisionAid)

**Wearable AI navigation for visually impaired users**, my final-year project. Object detection runs on the device and turns what the camera sees into spoken alerts.

```mermaid
flowchart LR
    A[Camera] --> D
    B[Range sensors] --> F
    subgraph PI [Raspberry Pi 4B - multithreaded Python]
        D[Frame capture] --> E[YOLO via ONNX + OpenCV] --> F[Alert logic]
    end
    F --> G[Spoken alerts - TTS]
    PI --> H[Flask dashboard: live video + diagnostics]
```

## `> highlights`

| | Project | Result |
|---|---|---|
| 🧠 | [RISC-V RV32I pipelined CPU](https://github.com/abdullah-bin-masaud/RISCV-RV32I-Pipelined-CPU) | 5-stage SystemVerilog core, **40/40 official riscv-tests**, runs C programs, 1,049 LUTs |
| ✅ | [Design verification](https://github.com/abdullah-bin-masaud/Digital-Design-Verification) | cocotb + SVA, **100% functional coverage**, catches 3/3 injected bugs |
| 🔧 | [STM32 FreeRTOS sensor node](https://github.com/abdullah-bin-masaud/STM32-FreeRTOS-Sensor-Node) | register-level drivers, **full board simulation in CI** (Renode) |
| 📡 | [ESP32 IoT monitoring](https://github.com/abdullah-bin-masaud/ESP32-IoT-Monitoring) | MQTT + alert rules + live dashboard, Last Will offline detection |
| 👁️ | [RoadScan](https://github.com/abdullah-bin-masaud/Road-Damage-Detection-YOLO) | YOLO11 segmentation, **mask mAP50 0.81 from 62 images**, Jetson / Pi ready |
| 📄 | [DocMind](https://github.com/abdullah-bin-masaud/DocMind-RAG-Assistant) | RAG over PDFs with page citations, FastAPI + React/TypeScript |

## `> projects by field`

<p align="center">
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/ai-ml-computer-vision"><img src="https://img.shields.io/badge/AI_%2F_ML_%2F_Vision-8b5cf6?style=for-the-badge" alt="AI / ML / Vision"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/digital-design-verification"><img src="https://img.shields.io/badge/RTL_%2F_DV-ef4444?style=for-the-badge" alt="RTL / DV"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/embedded-systems"><img src="https://img.shields.io/badge/Embedded_%2F_IoT-f59e0b?style=for-the-badge" alt="Embedded / IoT"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/software-qa-data"><img src="https://img.shields.io/badge/Software_%2F_QA-ec4899?style=for-the-badge" alt="Software / QA"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/devops-cloud"><img src="https://img.shields.io/badge/DevOps-0ea5e9?style=for-the-badge" alt="DevOps"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/networking-iot"><img src="https://img.shields.io/badge/Networking-10b981?style=for-the-badge" alt="Networking"></a>
</p>

<details open>
<summary><b>AI, Machine Learning &amp; Computer Vision</b> (7 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[VisionAid - Smart Navigation for the Visually Impaired](https://github.com/abdullah-bin-masaud/VisionAid)** | Final-year project. Wearable system running YOLO object detection through ONNX and OpenCV on a Raspberry Pi 4B, with spoken alerts and a Flask dashboard. | `Python` `YOLO` `OpenCV` `ONNX` `Raspberry Pi` |
| **[RoadScan - Pothole Segmentation & Severity](https://github.com/abdullah-bin-masaud/Road-Damage-Detection-YOLO)** | YOLO11n-seg fine-tuned on 62 images in three controlled experiments: augmentation raised mask mAP50 from 0.61 to 0.81. Severity scoring, video/CSV reports, ONNX export, Jetson and Raspberry Pi deployment. | `PyTorch` `YOLO11` `ONNX` `OpenCV` `Edge AI` |
| **[DocMind - RAG Document Assistant](https://github.com/abdullah-bin-masaud/DocMind-RAG-Assistant)** | Ask questions about PDFs and get answers with page citations. Hybrid retrieval, grounded LLM answers with an offline fallback, FastAPI + PostgreSQL + React/TypeScript, Docker and CI. | `LLM` `RAG` `FastAPI` `React` `PostgreSQL` |
| **[IT Job Market Insights](https://github.com/abdullah-bin-masaud/it-job-market-insights)** | Data analysis of 2,081 IT job postings from 411 companies: most requested skills, junior vs senior share and remote vs local hiring, with a reproducible pandas pipeline and charts. | `Python` `Pandas` `Matplotlib` |
| **[Medical Image Segmentation](https://github.com/abdullah-bin-masaud/AI-Medical-Image-Segmentation)** | CNN pipeline for region-of-interest segmentation with data augmentation, evaluated using Dice and IoU. | `Python` `OpenCV` `CNN` |
| **[Churn & Default Risk Engine](https://github.com/abdullah-bin-masaud/Customer-Churn-Risk-Predictive-Engine)** | Classification models with class-imbalance handling, feature selection and ROC-AUC tuning. | `Scikit-Learn` `Pandas` `Python` |
| **[Traffic & Pedestrian Counter](https://github.com/abdullah-bin-masaud/Traffic-Pedestrian-Vehicle-Counter)** | Real-time tracking and counting from camera feeds. | `Python` `OpenCV` |

</details>

<details open>
<summary><b>Digital Design &amp; Verification</b> (2 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[RISC-V RV32I 5-Stage Pipelined CPU](https://github.com/abdullah-bin-masaud/RISCV-RV32I-Pipelined-CPU)** | SystemVerilog CPU with full forwarding, load-use stalls and branch flushing. Passes 40/40 official riscv-tests, runs C programs (CPI 1.06-1.45), Verilator-clean, 1,049 LUTs on Xilinx 7-series (Yosys). | `SystemVerilog` `RISC-V` `Verilator` `Yosys` `Computer Architecture` |
| **[Verification of FIFO, UART & APB IP](https://github.com/abdullah-bin-masaud/Digital-Design-Verification)** | cocotb testbenches with reference models and scoreboards, 100% functional coverage, 13 SystemVerilog assertions, and bug injection proving the tests catch 3/3 real bugs. | `cocotb` `SVA` `SystemVerilog` `Functional Coverage` |

</details>

<details>
<summary><b>Embedded Systems &amp; IoT</b> (3 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[STM32 FreeRTOS Sensor Node](https://github.com/abdullah-bin-masaud/STM32-FreeRTOS-Sensor-Node)** | STM32F407 + FreeRTOS: register-level I2C/UART drivers, Si7021 sensor with CRC, alarms with hysteresis, CLI and binary telemetry. 272 host unit checks and a full Renode board simulation in CI. | `STM32` `FreeRTOS` `Embedded C` `I2C` `Renode` |
| **[ESP32 IoT Monitoring](https://github.com/abdullah-bin-masaud/ESP32-IoT-Monitoring)** | ESP32 + Si7021 over MQTT (Last Will, back-off, watchdog), FastAPI server with alert rules and offline detection, live WebSocket dashboard, simulator and Docker Compose. | `ESP32` `MQTT` `FastAPI` `WebSocket` `PlatformIO` |
| **[PIC18 & Microcontroller Labs](https://github.com/abdullah-bin-masaud/Embedded-Labs)** | IR attendance counter with interrupts and EEPROM, UART signal unit, and sensor alert circuits; Embedded C on PIC18F4550, Proteus, logic simulations in CI. | `Embedded C` `PIC18` `Proteus` `UART` |

</details>

<details>
<summary><b>Software, Automation &amp; QA</b> (6 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[AI Job-Search Copilot](https://github.com/abdullah-bin-masaud/AI-Job-Search-Copilot)** | Collects jobs from public sources, filters and ranks them by CV match, and writes truthful cover letters with free LLMs; a truth check rejects any skill not in the profile. Standard library only. | `Python` `LLM` `Automation` `ATS` |
| **[Inventory Management REST API](https://github.com/abdullah-bin-masaud/inventory-api)** | FastAPI backend with JWT auth and admin/staff roles, stock movements with an audit trail, low-stock alerts and reports. SQLAlchemy 2.0, pytest, Docker and GitHub Actions CI. | `FastAPI` `SQLAlchemy` `JWT` `Docker` `CI/CD` |
| **[ATS Resume Matcher](https://github.com/abdullah-bin-masaud/ats-resume-matcher)** | Flask web app and REST API that scores a resume PDF against a job description like an applicant tracking system, listing matched and missing skills. Tested, Dockerized, CI. | `Flask` `REST API` `pytest` `Docker` |
| **[REST API Quality Validation](https://github.com/abdullah-bin-masaud/Flask-REST-API-Testing)** | Validation of response codes, payloads, latency and concurrent-client edge cases. | `Flask` `REST` `Testing` |
| **[Data Validation & QA Pipeline](https://github.com/abdullah-bin-masaud/Python-Data-QA-Pipeline)** | Audits for missing values, outliers, duplicates and model regressions. | `Pandas` `NumPy` `QA` |
| **[Coursework: ML & Rent-a-Car Platform](https://github.com/abdullah-bin-masaud/BCE-Projects)** | Python machine learning exercises and a PHP/MySQL vehicle rental system. | `PHP` `MySQL` `Python` |

</details>

<details>
<summary><b>DevOps &amp; Cloud</b> (3 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[3-Tier Containerized Platform](https://github.com/abdullah-bin-masaud/cloudnative-3tier-platform)** | NGINX reverse proxy, Node.js API and PostgreSQL orchestrated with Docker Compose, with a GitHub Actions pipeline. | `Docker` `NGINX` `Node.js` `PostgreSQL` `CI/CD` |
| **[Docker CI/CD Lab](https://github.com/abdullah-bin-masaud/devops-lab)** | Dockerized NGINX page with automated shell tests and a GitHub Actions workflow. | `Docker` `GitHub Actions` `Shell` |
| **[Linux Server Health Monitor](https://github.com/abdullah-bin-masaud/linux-server-monitor)** | Bash script reporting connectivity, memory and disk usage. | `Bash` `Linux` |

</details>

<details>
<summary><b>Networking</b> (2 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[TCP/IP Client-Server System](https://github.com/abdullah-bin-masaud/TCP-IP-Client-Server)** | Multithreaded socket application with custom framing and checksum verification. | `Python` `Sockets` `TCP/IP` |
| **[Video & Sensor Dashboard](https://github.com/abdullah-bin-masaud/Realtime-Video-Sensor-Dashboard)** | Live camera video and sensor telemetry streamed to the browser. | `Flask` `IoT` `HTTP` |

</details>

## `> stack`

<p align="center"><img src="https://skillicons.dev/icons?i=py,c,cpp,ts,react,fastapi,postgres,pytorch,opencv,raspberrypi,arduino,docker,githubactions,linux,git&perline=15" alt="Python, C, C++, TypeScript, React, FastAPI, PostgreSQL, PyTorch, OpenCV, Raspberry Pi, Arduino/ESP32, Docker, GitHub Actions, Linux, Git"></p>

<p align="center"><sub>Also: SystemVerilog · RISC-V · cocotb · Verilator · Yosys · STM32 · FreeRTOS · ESP32 · MQTT · Renode · YOLO · ONNX · LLM/RAG · PIC18 · TCP/IP</sub></p>
