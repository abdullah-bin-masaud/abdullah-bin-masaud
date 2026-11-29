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
focus:      [Edge AI, Computer Vision, Embedded Systems, Python, DevOps]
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

## `> projects by field`

<p align="center">
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/ai-ml-computer-vision"><img src="https://img.shields.io/badge/AI_%2F_ML_%2F_Vision-8b5cf6?style=for-the-badge" alt="AI / ML / Vision"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/devops-cloud"><img src="https://img.shields.io/badge/DevOps-0ea5e9?style=for-the-badge" alt="DevOps"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/embedded-systems"><img src="https://img.shields.io/badge/Embedded-f59e0b?style=for-the-badge" alt="Embedded"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/networking-iot"><img src="https://img.shields.io/badge/Networking-10b981?style=for-the-badge" alt="Networking"></a>
<a href="https://github.com/abdullah-bin-masaud/engineering-projects/tree/main/software-qa-data"><img src="https://img.shields.io/badge/Software_%2F_QA-ec4899?style=for-the-badge" alt="Software / QA"></a>
</p>

<details open>
<summary><b>AI, Machine Learning &amp; Computer Vision</b> (5 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[VisionAid - Smart Navigation for the Visually Impaired](https://github.com/abdullah-bin-masaud/VisionAid)** | Final-year project. Wearable system running YOLO object detection through ONNX and OpenCV on a Raspberry Pi 4B, with spoken alerts and a Flask dashboard. | `Python` `YOLO` `OpenCV` `ONNX` `Raspberry Pi` |
| **[IT Job Market Insights](https://github.com/abdullah-bin-masaud/it-job-market-insights)** | Data analysis of 2,081 IT job postings from 411 companies: most requested skills, junior vs senior share and remote vs local hiring, with a reproducible pandas pipeline and charts. | `Python` `Pandas` `Matplotlib` |
| **[Medical Image Segmentation](https://github.com/abdullah-bin-masaud/AI-Medical-Image-Segmentation)** | CNN pipeline for region-of-interest segmentation with data augmentation, evaluated using Dice and IoU. | `Python` `OpenCV` `CNN` |
| **[Churn & Default Risk Engine](https://github.com/abdullah-bin-masaud/Customer-Churn-Risk-Predictive-Engine)** | Classification models with class-imbalance handling, feature selection and ROC-AUC tuning. | `Scikit-Learn` `Pandas` `Python` |
| **[Traffic & Pedestrian Counter](https://github.com/abdullah-bin-masaud/Traffic-Pedestrian-Vehicle-Counter)** | Real-time tracking and counting from camera feeds. | `Python` `OpenCV` |

</details>

<details open>
<summary><b>DevOps &amp; Cloud</b> (3 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[3-Tier Containerized Platform](https://github.com/abdullah-bin-masaud/cloudnative-3tier-platform)** | NGINX reverse proxy, Node.js API and PostgreSQL orchestrated with Docker Compose, with a GitHub Actions pipeline. | `Docker` `NGINX` `Node.js` `PostgreSQL` `CI/CD` |
| **[Docker CI/CD Lab](https://github.com/abdullah-bin-masaud/devops-lab)** | Dockerized NGINX page with automated shell tests and a GitHub Actions workflow. | `Docker` `GitHub Actions` `Shell` |
| **[Linux Server Health Monitor](https://github.com/abdullah-bin-masaud/linux-server-monitor)** | Bash script reporting connectivity, memory and disk usage. | `Bash` `Linux` |

</details>

<details>
<summary><b>Embedded Systems</b> (3 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[PIC18 Attendance System](https://github.com/abdullah-bin-masaud/PIC18-Automated-Attendance-System)** | Interrupt-driven two-way IR entry counting with logs kept in EEPROM. | `Embedded C` `PIC18` `Proteus` |
| **[PIC18 Signal Communication Unit](https://github.com/abdullah-bin-masaud/PIC18-Signal-Communication-Unit)** | Interrupt-driven signal processing with persistent EEPROM log storage. | `Embedded C` `PIC18` `UART` |
| **[Sensor & Alert Circuits](https://github.com/abdullah-bin-masaud/Microcontroller-Sensor-Control-Alert-Circuits)** | Water level indicator, LDR street light controller and fire alert circuits. | `Sensors` `Electronics` |

</details>

<details>
<summary><b>Networking &amp; IoT</b> (2 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[TCP/IP Client-Server System](https://github.com/abdullah-bin-masaud/TCP-IP-Client-Server)** | Multithreaded socket application with custom framing and checksum verification. | `Python` `Sockets` `TCP/IP` |
| **[Video & Sensor Dashboard](https://github.com/abdullah-bin-masaud/Realtime-Video-Sensor-Dashboard)** | Live camera video and sensor telemetry streamed to the browser. | `Flask` `IoT` `HTTP` |

</details>

<details>
<summary><b>Software, QA &amp; Data</b> (6 projects)</summary>

| Project | What it does | Tech |
|---|---|---|
| **[Inventory Management REST API](https://github.com/abdullah-bin-masaud/inventory-api)** | FastAPI backend with JWT auth and admin/staff roles, stock movements with an audit trail, low-stock alerts and reports. SQLAlchemy 2.0, pytest, Docker and GitHub Actions CI. | `FastAPI` `SQLAlchemy` `JWT` `Docker` `CI/CD` |
| **[ATS Resume Matcher](https://github.com/abdullah-bin-masaud/ats-resume-matcher)** | Flask web app and REST API that scores a resume PDF against a job description like an applicant tracking system, listing matched and missing skills. Tested, Dockerized, CI. | `Flask` `REST API` `pytest` `Docker` |
| **[REST API Quality Validation](https://github.com/abdullah-bin-masaud/Flask-REST-API-Testing)** | Validation of response codes, payloads, latency and concurrent-client edge cases. | `Flask` `REST` `Testing` |
| **[Data Validation & QA Pipeline](https://github.com/abdullah-bin-masaud/Python-Data-QA-Pipeline)** | Audits for missing values, outliers, duplicates and model regressions. | `Pandas` `NumPy` `QA` |
| **[Coursework: ML & Rent-a-Car Platform](https://github.com/abdullah-bin-masaud/BCE-Projects)** | Python machine learning exercises and a PHP/MySQL vehicle rental system. | `PHP` `MySQL` `Python` |
| **[Automatic Job Applier](https://github.com/abdullah-bin-masaud/Automatic-Job-Applier)** | Matches job posts to the right CV and prepares tailored applications. | `Python` `Automation` `SMTP` |

</details>

## `> stack`

<p align="center"><img src="https://skillicons.dev/icons?i=py,c,cpp,js,php,mysql,flask,opencv,sklearn,raspberrypi,docker,githubactions,linux,git&perline=14" alt="Python, C, C++, JavaScript, PHP, MySQL, Flask, OpenCV, Scikit-Learn, Raspberry Pi, Docker, GitHub Actions, Linux, Git"></p>

<p align="center"><sub>Also: YOLO · ONNX · NumPy · Matplotlib · PIC18 · UART · Proteus · MPLAB X · TCP/IP · Wireshark</sub></p>
