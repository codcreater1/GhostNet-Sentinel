# 🛰️ GhostNet Sentinel v2.0

> **High-Performance Infrastructure Monitoring & Real-Time Alert System.**

![Status](https://img.shields.io/badge/Status-Operational-brightgreen?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-2.0.0-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-orange?style=for-the-badge)
![Maintained](https://img.shields.io/badge/Maintained-Yes-cyan?style=for-the-badge)

---

## ⚡ Overview

**GhostNet Sentinel** is a professional-grade monitoring suite designed for high-availability infrastructure. Built with a microservices mindset, it leverages **Docker** to provide a seamless, isolated, and scalable monitoring experience.

### 🎭 Why GhostNet?

In a world where downtime costs reputation, GhostNet keeps you ahead. With its **Terminal UI Dashboard** and **Elite Discord Integration**, you'll catch failures before they catch you.

---

## ✨ Key Features

- 🕵️ **Intelligent Heartbeat:** Continuous monitoring of mission-critical nodes with sub-second precision.
- 🤖 **Discord Elite Alerts:** Beautifully formatted, developer-centric alerts using `diff` syntax for instant readability.
- 📊 **Visual Terminal UI:** A hacker-style dashboard built with `blessed-contrib` to track metrics in real-time.
- 🐳 **Dockerized Engine:** Deploy anywhere in seconds. Zero dependency hell.
- 🛠️ **DevOps Jargon Integrated:** Professional log levels (`SYSTEM_INIT`, `CRITICAL_FAILURE`, `RECOVERY_SUCCESS`).

---

## 📸 System Preview

### 🖥️ Monitoring Dashboard
*Real-time metrics and connectivity status visualized in terminal.*

![Dashboard](https://github.com/user-attachments/assets/94727d76-5bfc-4658-9610-8c572a2b08e1)

### 💬 Discord Incident Reports
*Automated recovery and failure alerts with technical trace IDs.*

![Discord Alerts](https://github.com/user-attachments/assets/92593045-493c-4e6c-a101-22638ee76bf1)

---

## 🛠️ Tech Stack

| Technology | Usage |
| --- | --- |
| **Node.js** | Core Execution Engine |
| **Docker** | Containerization & Orchestration |
| **Axios** | Network Request Interceptor |
| **Blessed-Contrib** | Terminal Data Visualization |
| **Discord API** | Real-time Incident Webhooks |

---

## 🚀 Quick Deployment

### 1. Requirements

- Docker & Docker Compose
- A Discord Webhook URL

### 2. Installation

```bash
git clone https://github.com/codcreater1/GhostNet-Sentinel.git
cd GhostNet-Sentinel
```

### 4. Run

```bash
docker-compose up -d
```

Dashboard will be available at `http://localhost:PORT` (check `docker-compose.yml` for the exposed port).

---

## 📁 Project Structure


---

## 👨‍💻 Author

**Murat Can Nergiz**
Computer Engineering Student & Junior Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/codcreater1)

<p align="center">Made with ❤️ for the DevOps community.</p>

### 3. Configuration

Create a `.env` file in the root directory:
