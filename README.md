<div align="center">

# End-to-End DevOps Deployment & Monitoring

**AWS EC2 • Ubuntu • Nginx • Docker • Docker Hub • Prometheus • Grafana • Node Exporter**

*Deploying a containerized personal portfolio website on AWS EC2 with full-stack observability across CPU, memory, disk, and network utilization.*

</div>

---

## 📌 Project Overview

This project implements a complete 5-phase DevOps workflow across two AWS EC2 Ubuntu instances:

1. **Application Server (`portfolio-server`)**: Hosts a personal portfolio website initially deployed with Nginx, then containerized using Docker (`nginx:alpine`), pushed to Docker Hub, and exposed via a running container on port `8000` while reporting system metrics through **Node Exporter** on port `9100`.
2. **Monitoring Server (`monitoring-server`)**: Runs **Prometheus** (`:9090`) to scrape metrics from the application server over its private IP address, and **Grafana** (`:3000`) to visualize real-time infrastructure health using Dashboard ID `1860` (*Node Exporter Full*).

---

## 🏗️ Project Architecture

```text
                        ┌───────────────────────────────────────┐
                        │               Internet                │
                        │   Browser: :80/:8000 | :9090 | :3000  │
                        └───────────────────┬───────────────────┘
                                            │
              ┌─────────────────────────────┴─────────────────────────────┐
              ▼                                                           ▼
┌───────────────────────────────┐                           ┌───────────────────────────────┐
│     EC2: portfolio-server     │                           │    EC2: monitoring-server     │
│        (Private IP)           │                           │         (Private IP)          │
│                               │                           │                               │
│  ┌─────────────────────────┐  │                           │  ┌─────────────────────────┐  │
│  │ Docker Container        │  │                           │  │ Grafana                 │  │
│  │ portfolio-container     │  │                           │  │ Dashboards on :3000     │  │
│  │ Nginx (8000 -> 80)      │  │                           │  └────────────┬────────────┘  │
│  └─────────────────────────┘  │                           │               │               │
│                               │                           │               ▼               │
│  ┌─────────────────────────┐  │     Scrape :9100          │  ┌─────────────────────────┐  │
│  │ Node Exporter           │◄─┼───────────────────────────┼──┤ Prometheus              │  │
│  │ Metrics on :9100        │  │    (AWS Private IP)       │  │ Server on :9090         │  │
│  └─────────────────────────┘  │                           │  └─────────────────────────┘  │
│                               │                           │                               │
│  Ports: 22, 80, 8000, 9100    │                           │  Ports: 22, 3000, 9090        │
└───────────────┬───────────────┘                           └───────────────────────────────┘
                │
                ▼
      Docker Hub Registry
  (salmanu87/portfolio:v1)
