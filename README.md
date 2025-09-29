# MERN-Docker-Compose

Dockerize a **MERN (MongoDB, Express, React, Node)** application using **Docker Compose** — this repository has separate services for **backend**, **frontend**, and **MongoDB**.

## 🚀 Features
- Containerized **backend** (Express + Node)
- Containerized **frontend** (React)
- **MongoDB** service running in a container
- All services connected via **Docker network**
- One-command setup using `docker-compose`

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/AbhayShaw0125/MERN-Docker-Compose.git
cd MERN-Docker-Compose
```
## 2. Build & Run with Docker Compose

Build and start all services:
```bash
docker-compose up --build
```
Stop all running services:
```bash
docker-compose down
```
Run in detached mode (background):
```bash
docker-compose up -d
```

## 3. Access the Application

- **Frontend** → [http://localhost:3000](http://localhost:3000)  
- **Backend API** → `http://localhost:<backend-port>/api/...`  
- **MongoDB** → `mongodb://mongo:27017/<dbname>`  
  > Note: `mongo` is the service name defined in `docker-compose.yaml`.
  
