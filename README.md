# 📡 Ubuntu Server Monitoring with SNMP, InfluxDB & Grafana

> **Network Monitoring & Infrastructure Supervision Laboratory**
>
> A complete monitoring solution for collecting, analyzing, storing and visualizing Ubuntu Server performance metrics using SNMP, Bash, InfluxDB and Grafana.

## 📌 Project Overview

This project implements a centralized monitoring system to supervise an Ubuntu Server from a Kali Linux Network Management System (NMS).

The solution uses the **SNMP protocol** to remotely collect system metrics, including CPU load, RAM usage, disk utilization, network traffic, running services and system uptime.

Collected metrics are processed through Bash scripts, stored in CSV files and InfluxDB, and visualized through Grafana dashboards and a custom PHP web interface.

An automated alerting mechanism detects abnormal resource usage and critical service failures.

## 🎯 Objectives

- Understand and implement SNMP-based network monitoring.
- Configure an SNMP agent on Ubuntu Server.
- Use Kali Linux as a Network Management System (NMS).
- Monitor CPU, RAM, disk, network and system uptime.
- Detect resource saturation and service failures.
- Implement automated alerts using Bash.
- Store historical monitoring data.
- Build visualization dashboards with Grafana.
- Automate monitoring tasks using Cron.

## 🏗️ Laboratory Architecture

The laboratory consists of two virtual machines running on VirtualBox.

| Component | Role | IP Address |
|---|---|---|
| Kali Linux | Network Management System (NMS) | 192.168.56.105 |
| Ubuntu Server 22.04 | SNMP Agent | 192.168.56.110 |

**Network configuration:** Host-Only Network — `192.168.56.0/24`

### Monitoring Architecture

```text
        KALI LINUX (NMS)
        192.168.56.105
               |
               | SNMP v1 / UDP 161
               |
               v
       UBUNTU SERVER 22.04
        192.168.56.110
          SNMP Agent
               |
               v
       System Metrics Collection
               |
               v
        Bash Monitoring Scripts
               |
        +------+------+
        |             |
        v             v
   CSV History    InfluxDB 1.8
                      |
                      v
                  Grafana
                      |
                      v
               Monitoring Dashboard

        PHP Web Dashboard
        Alerting System
        Cron Automation
```

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Kali Linux | Monitoring station (NMS) |
| Ubuntu Server 22.04 | Supervised server |
| SNMP v1 | Remote metric collection |
| Net-SNMP | SNMP agent and management tools |
| Bash | Monitoring and automation scripts |
| InfluxDB 1.8 | Time-series database |
| Grafana 10 | Metrics visualization |
| PHP 8 | Custom monitoring dashboard |
| Apache | Web server |
| Cron | Scheduled tasks |
| VirtualBox 7 | Virtualization |

## ⚙️ Main Features

### 1. SNMP Agent Configuration

Deployment and configuration of `snmpd` on Ubuntu Server.

- SNMP agent listening on UDP port 161.
- Remote access from the Kali NMS.
- System information exposure.
- Monitoring of CPU, memory, disk and processes.
- SNMP MIB and OID exploration.

### 2. Automated Monitoring Scripts

Eight Bash scripts were developed to automate monitoring operations.

| Script | Function |
|---|---|
| `monitor_resources.sh` | CPU, RAM, disk and uptime monitoring |
| `detect_services.sh` | Detection of critical service states |
| `monitor_network.sh` | Network interfaces, traffic and errors |
| `traffic_monitor.sh` | Real-time traffic monitoring |
| `alert_system.sh` | Threshold verification and alert generation |
| `historical_collector.sh` | Historical metrics collection in CSV |
| `analyze_data.sh` | Statistical analysis and trend monitoring |
| `export_influxdb.sh` | Metrics export to InfluxDB |

### 3. Alerting & Anomaly Detection

A threshold-based alerting mechanism identifies abnormal system behavior.

| Metric | Warning | Critical |
|---|---:|---:|
| CPU Load | > 2.0 | > 3.0 |
| RAM Usage | > 80% | > 90% |
| Disk Usage | > 80% | > 90% |
| Critical Services | — | Service stopped |

Alerts include:
- WARNING and CRITICAL severity levels.
- Timestamped alert logs.
- Desktop notifications.
- Detection of stopped critical services.

### 4. Historical Data Collection

Monitoring data is automatically recorded in daily CSV files.

Collected information includes:
- Timestamp.
- CPU load.
- RAM utilization.
- Disk usage.
- Number of processes.

The analysis script calculates averages, maximum values and recent monitoring trends.

### 5. InfluxDB Integration

InfluxDB 1.8 is used to store time-series monitoring data.

Database: `snmp_metrics`

Measurements include:

- `cpu_load`
- `ram`
- `disk`
- `uptime`

Bash scripts export the collected metrics through the InfluxDB HTTP API.

### 6. Grafana Dashboard

Grafana provides a centralized visualization interface with five monitoring panels:

1. CPU Load — Time Series.
2. RAM Usage — Gauge.
3. Disk Usage — Gauge.
4. Current CPU Load — Stat.
5. Server Uptime — Stat.

Threshold-based visualization helps identify abnormal resource consumption.

### 7. Custom PHP Dashboard

A web-based dashboard provides an alternative monitoring interface.

Features:
- Server status (ONLINE / OFFLINE).
- CPU load with color-coded indicators.
- RAM utilization progress bar.
- Critical services status.
- Automatic refresh every 10 seconds.

### 8. Automation with Cron

Scheduled tasks automate the monitoring workflow.

| Task | Frequency |
|---|---|
| Historical metrics collection | Every minute |
| Alert verification | Every 5 minutes |
| InfluxDB export | Every 5 minutes |
| Logs and CSV cleanup | Weekly |

## 🧪 Testing & Validation

Several tests were performed to validate the monitoring system.

| Test | Expected Behavior |
|---|---|
| SNMP connectivity | Successful remote queries |
| CPU stress simulation | WARNING / CRITICAL alert |
| RAM stress simulation | High memory usage detection |
| Service monitoring | Detection of stopped services |
| Historical collection | CSV records generated |
| InfluxDB integration | Metrics successfully stored |
| Grafana visualization | Monitoring panels updated |

### Example Alert Logs

```text
[CRITICAL] RAM critical: 96% used
[WARNING] CPU load elevated: 2.50
[CRITICAL] Critical service stopped: mysql
```

## 🔐 Security Considerations

This laboratory uses SNMPv1 for educational purposes.

SNMPv1 has important security limitations:

- Community strings are transmitted in cleartext.
- No strong authentication mechanism.
- No encryption of management traffic.

**Recommended production improvements:**

- Migrate to SNMPv3 with authentication and encryption.
- Restrict UDP port 161 using firewall rules.
- Apply least-privilege access policies.
- Avoid default community strings.
- Secure database credentials.
- Restrict access to monitoring dashboards.

## 📂 Project Structure

```text
snmp-server-monitoring/
│
├── bin/
│   ├── monitor_resources.sh
│   ├── detect_services.sh
│   ├── monitor_network.sh
│   ├── traffic_monitor.sh
│   ├── alert_system.sh
│   ├── historical_collector.sh
│   ├── analyze_data.sh
│   └── export_influxdb.sh
│
├── config/
│   └── monitoring configuration files
│
├── data/
│   └── metrics_YYYY-MM-DD.csv
│
├── logs/
│   ├── alerts.log
│   └── influx_export.log
│
├── web/
│   └── snmp_dashboard.php
│
└── README.md
```

## 🚀 Possible Improvements

- Implement SNMPv3 authentication and encryption.
- Add email notifications.
- Integrate Grafana Alerting.
- Extend monitoring to multiple Ubuntu servers.
- Integrate Nagios for advanced infrastructure monitoring.
- Improve anomaly detection using historical metrics.

## 🎓 Skills Developed

- Network Administration
- SNMP Protocol & MIB/OID Exploration
- Linux System Administration
- Bash Scripting & Automation
- Infrastructure Monitoring
- Alert Management
- Time-Series Data Management
- Grafana Dashboard Development
- InfluxDB Integration
- Network Troubleshooting
- Basic Security Monitoring

## 👩‍💻 Author

**Emna Daoud**

Professional Master's Student in IT Audit and Security  
FSEGS — University of Sfax, Tunisia

- GitHub: [@emna401](https://github.com/emna401)

---

*Academic Laboratory Project — Network Administration, 2025–2026.*
