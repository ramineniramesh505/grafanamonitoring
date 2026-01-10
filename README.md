# Centralized Monitoring & Logging Stack

This repository/document explains how to set up a **centralized monitoring and logging solution** using **Grafana, Prometheus, Loki, and Promtail** with **Docker & Docker Compose**.

The setup is suitable for **DevOps / SRE / Cloud Operations** teams to monitor system metrics, application metrics, and logs from multiple Linux servers and containers.

---

## 📌 Architecture Overview

**Components:**

* **Grafana** – Visualization & dashboards
* **Prometheus** – Metrics collection & storage
* **Node Exporter** – Host-level metrics (CPU, memory, disk, network)
* **Loki** – Log aggregation system
* **Promtail** – Log shipping agent
* **Alertmanager** – Alerting and notifications

**Flow:**

```
Servers / Containers
        ↓
   Promtail → Loki → Grafana (Logs)
        ↓
 Node Exporter → Prometheus → Grafana (Metrics)
```

---

## 🚀 Features

* Centralized log collection from multiple VMs
* Real-time metrics monitoring
* Pre-built Grafana dashboards
* Powerful log search using LogQL
* Alerting for CPU, memory, disk, and service failures
* Fully containerized using Docker

---

## 🛠 Prerequisites

* Linux server (RHEL / CentOS / Rocky / Alma / Ubuntu)
* Docker Engine
* Docker Compose v2
* Minimum 4 GB RAM (recommended)
* Open ports:

  * `3000` – Grafana
  * `9090` – Prometheus
  * `3100` – Loki

---

## 📦 Installation Summary

1. Install Docker & Docker Compose
2. Clone or copy monitoring configuration files
3. Start services using Docker Compose
4. Access Grafana UI
5. Configure data sources & dashboards

---

## ▶️ Start the Monitoring Stack

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

---

## 🌐 Access URLs

| Service    | URL                     |
| ---------- | ----------------------- |
| Grafana    | http://<SERVER-IP>:3000 |
| Prometheus | http://<SERVER-IP>:9090 |
| Loki       | http://<SERVER-IP>:3100 |

**Default Grafana Login:**

* Username: `admin`
* Password: `admin`

---

## 📊 Grafana Dashboards

Recommended dashboards:

* Node Exporter Full (CPU, RAM, Disk)
* Docker Container Metrics
* Loki Logs Overview
* Application Logs Dashboard

Dashboards can be imported using **Grafana Dashboard ID** or JSON files.

---

## 🔔 Alerting

Alerts can be configured for:

* High CPU usage
* Low disk space
* Memory saturation
* Service down
* Log error patterns

Alertmanager supports:

* Email notifications
* Slack alerts
* Webhooks

---

## ➕ Adding More Servers

To add another VM:

1. Install **Promtail** and **Node Exporter** on the VM
2. Update Prometheus scrape configuration
3. Restart Prometheus container

Logs and metrics will automatically appear in Grafana.

---

## 🔐 Security Best Practices

* Change default Grafana password
* Restrict ports using firewall
* Enable HTTPS using reverse proxy (Nginx)
* Use role-based access in Grafana

---

## 📁 Directory Structure

```
monitoring/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── loki/
│   └── loki-config.yml
├── promtail/
│   └── promtail-config.yml
└── grafana/
    └── dashboards/
```

---

## 🧪 Use Cases

* Infrastructure monitoring
* Application log analysis
* Incident troubleshooting
* Capacity planning
* SLA & uptime monitoring

---

## 👤 Author

**Ramesh Ramineni**
Cloud Support Engineer | SRE | DevOps Engineer

---

## 📄 License

This setup is intended for **internal use, labs, and learning purposes**. Please review individual component licenses (Grafana, Prometheus, Loki) before using in production.

---

✅ Status

✔ Tested with Docker & Docker Compose
✔ Suitable for production with proper sizing and security hardening

Happy Monitoring 🚀

✔ Tested with Docker & Docker Compose
✔ Suitable for production with proper sizing and security hardening

---

Happy Monitorin
