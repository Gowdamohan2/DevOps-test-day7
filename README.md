# 🖥️ System Resource Monitoring with Netdata – Task 7

This project demonstrates how to monitor **system and application performance metrics** using **Netdata** running in Docker.

---

## 🎯 Objective

Install and configure **Netdata** to visualize **CPU, memory, disk, Docker containers, and system alerts**.

---

## 🛠️ Tools & Technologies

- **Netdata** – Free, open-source real-time monitoring tool.
- **Docker** – For containerized deployment.

---

## 📌 What I Did

1. Pulled and ran the **Netdata** container:
   ```bash
   docker run -d --name=netdata -p 19999:19999 netdata/netdata
   ```
2. Accessed the dashboard at:
   ```
   http://localhost:19999
   ```
3. Monitored:
   - CPU Usage
   - Memory Utilization
   - Disk I/O and Space
   - Running Docker Containers
4. Explored alerts and chart panels.
5. Checked logs in:
   ```
   /var/log/netdata
   ```

---

## 📊 Metrics Visualized

Netdata automatically scrapes:
- **CPU Metrics** – Utilization %, load average, per-core usage.
- **Memory Metrics** – Used, cached, buffered memory.
- **Disk Metrics** – Reads/writes, I/O wait time, free space.
- **Network Metrics** – Bandwidth in/out, packets dropped.
- **Docker Metrics** – Container CPU, memory, I/O.
- **System Health Alerts** – Triggered when thresholds are exceeded.

---

## 📷 Screenshots

### 📌 Dashboard Overview
![Dashboard](./images/dashbord.png)

### 📌 CPU Usage
![CPU](./images/cpu.png)

### 📌 Memory Usage
![Memory](./images/memory.png)

### 📌 Disk Usage
![Disk](./images/disk.png)

### 📌 Metrics List
![Metrics](./images/system%20metrics.png)

### 📌 Active Alerts
![Alerts](./images/alert.png)

---

## 📂 Logs Location

Netdata logs are stored in:
```
/var/log/netdata
```

---

✅ **Task Completed Successfully**
