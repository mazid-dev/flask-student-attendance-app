# 🎓 Flask Student Attendance App - Docker Deployment

This project focuses on the **containerization and networking** of a Flask-based Student Attendance Application. It simulates a real-world DevOps environment where a backend service communicates with a persistent MySQL database using isolated Docker networks.

---

## 🏗️ Project Overview
The goal of this phase was to move beyond simple containers and implement **multi-container communication**, environment variable management, and resource monitoring.

### Key Implementations:
- **Containerization:** Built a custom Docker image for the Flask Backend.
- **Networking:** Created a dedicated Docker bridge network for secure inter-container communication.
- **Database:** Deployed a MySQL container with persistent environment configurations.
- **Observability:** Monitored logs and system resources (CPU/Memory) to ensure stability.

---

## 🛠️ Tech Stack
- **Backend:** Python Flask
- **Database:** MySQL 8.0
- **Containerization:** Docker
- **OS:** Ubuntu/Linux
- **Monitoring:** Docker Stats & Logs

---

## 🚀 Deployment Workflow

### 1. Networking Setup
Created a custom network to allow the Flask app to find the MySQL container by its name:
```bash
docker network create attendance-net
