# Nagios XI Monitoring Setup on OCI (Oracle Cloud Infrastructure)

## Objective

Deploy a centralized Nagios XI Monitoring Server and monitor Linux Application Servers using NCPA Agents.

---

# Environment Details

## Server 1 - Nagios XI Server

| Parameter | Value |
|------------|---------|
| Hostname | nagios-server |
| Purpose | Central Monitoring Server |
| Public IP | Used for GUI Access |
| Private IP | 10.0.0.74 |

---

## Server 2 - Application Server 1

| Parameter | Value |
|------------|---------|
| Hostname | app-server-01 |
| Purpose | Monitored Host |
| Private IP | 10.0.0.30 |

---

## Server 3 - Application Server 2

| Parameter | Value |
|------------|---------|
| Hostname | app-server-02 |
| Purpose | Monitored Host |
| Private IP | 10.0.0.112 |

---

# Architecture

```text
                Internet
                    |
                    |
            Public IP (Nagios Server)
                    |
          +--------------------+
          |    Nagios XI       |
          |    10.0.0.74       |
          +--------------------+
                /       \
               /         \
              /           \
             /             \
            /               \
+----------------+   +----------------+
| app-server-01  |   | app-server-02  |
|   10.0.0.30    |   |   10.0.0.112   |
| NCPA Agent     |   | NCPA Agent     |
+----------------+   +----------------+
```

---

# Security List Configuration

Open the following ports on the Nagios Server subnet:

| Source | Protocol | Port | Purpose |
|----------|----------|--------|----------|
| 0.0.0.0/0 | TCP | 80 | HTTP |
| 0.0.0.0/0 | TCP | 443 | HTTPS |
| 0.0.0.0/0 | TCP | 22 | SSH |
| 0.0.0.0/0 | ICMP | All | Ping |

---

# Step 1 - Deploy Nagios XI Server

SSH into Nagios Server:

```bash
ssh opc@<Public-IP>
```

Switch to root:

```bash
sudo su -
```

Install prerequisites:

```bash
dnf update -y
dnf install wget curl unzip -y
```

Download Nagios XI:

```bash
cd /tmp

wget https://assets.nagios.com/downloads/nagiosxi/xi-latest.tar.gz
```

Extract package:

```bash
tar -xzf xi-latest.tar.gz
```

Navigate to extracted folder:

```bash
cd nagiosxi
```

Run installer:

```bash
./fullinstall
```

Installation takes approximately 20–30 minutes.

---

# Step 2 - Access Nagios XI GUI

Open browser:

```text
http://<Nagios-Public-IP>/nagiosxi
```

Example:

```text
http://129.xxx.xxx.xxx/nagiosxi
```

Complete initial setup wizard.

Create:

- Admin Username
- Password
- Email Address

Login to Nagios XI Dashboard.

---

# Step 3 - Verify Nagios Services

```bash
sudo systemctl status httpd
```

```bash
sudo systemctl status php-fpm
```

```bash
sudo systemctl status mysqld
```

```bash
sudo systemctl status nagios
```

---

# Step 4 - Install NCPA Agent on Application Server

Login to app-server-01:

```bash
ssh opc@<Public-IP>
```

Download NCPA:

```bash
cd /tmp

wget https://assets.nagios.com/downloads/ncpa/ncpa-latest.el9.x86_64.rpm
```

Install package:

```bash
sudo dnf install -y ./ncpa-latest.el9.x86_64.rpm
```

---

# Step 5 - Configure NCPA Token

Edit configuration:

```bash
sudo vi /usr/local/ncpa/etc/ncpa.cfg
```

Locate:

```text
community_string = mytoken
```

Save file.

---

# Step 6 - Enable NCPA Service

```bash
sudo systemctl enable ncpa_listener
```

```bash
sudo systemctl start ncpa_listener
```

Verify:

```bash
sudo systemctl status ncpa_listener
```

Expected:

```text
Active: active (running)
```

---

# Step 7 - Open Firewall Port

```bash
sudo firewall-cmd --permanent --add-port=5693/tcp
```

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-ports
```

Expected:

```text
5693/tcp
```

---

# Step 8 - Verify Agent Connectivity

From Nagios Server:

```bash
curl -k https://10.0.0.30:5693
```

Expected:

```text
HTTP/1.1 302 FOUND
Location: /login
```

This confirms:

- Agent Running
- Port Reachable
- Network Connectivity Working

---

# Step 9 - Add Host in Nagios XI

Login:

```text
Nagios XI Dashboard
```

Navigate:

```text
Configure
→ Configuration Wizards
→ NCPA
```

---

# Step 10 - Connect to NCPA

Host Information:

```text
Host Name:
app-server-01

Address:
10.0.0.30

Port:
5693

Token:
mytoken
```

Click:

```text
Connect to NCPA
```

---

# Step 11 - Configure Monitoring

Selected Metrics:

```text
CPU Usage
Memory Usage
Disk Usage
Swap Usage
User Count
Host Alive
```

---

# Step 12 - Configure Service Monitoring

Examples:

```text
SSH Service
```

Service Name:

```text
sshd
```

Expected Status:

```text
Running
```

---

Example:

```text
Apache Service
```

Service Name:

```text
httpd
```

Expected Status:

```text
Running
```

---

# Step 13 - Apply Configuration

Click:

```text
Finish
```

Then:

```text
Apply Configuration
```

Expected:

```text
Configuration Applied Successfully
```

---

# Step 14 - Verify Monitoring

Navigate:

```text
Views
→ Host Status
```

Expected:

```text
app-server-01
UP
```

---

Navigate:

```text
Views
→ Service Status
```

Expected:

```text
CPU Usage
Memory Usage
Disk Usage
Swap Usage
User Count
```

All should display:

```text
OK
```

---

# Health Dashboard Monitoring

Nagios XI Dashboard provides:

## Host Monitoring

- Host Up/Down
- Host Reachability
- Packet Loss
- Response Time

---

## Resource Monitoring

- CPU Usage
- Memory Usage
- Swap Usage
- Disk Utilization

---

## Service Monitoring

- SSH Service
- Apache Service
- Custom Linux Services

---

## Process Monitoring

- Process Count
- Running Processes

---

## Alerting

Nagios generates alerts for:

- Host Down
- Service Down
- High CPU Usage
- Memory Threshold Breach
- Disk Space Utilization

---

# Alert Validation Test

## Test 1 - Stop NCPA Agent

```bash
sudo systemctl stop ncpa_listener
```

Expected:

```text
CRITICAL
NCPA Agent Not Responding
```

---

Recovery:

```bash
sudo systemctl start ncpa_listener
```

Expected:

```text
OK
```

---

## Test 2 - Stop Apache Service

```bash
sudo systemctl stop httpd
```

Expected:

```text
Apache Service
CRITICAL
```

Recovery:

```bash
sudo systemctl start httpd
```

Expected:

```text
OK
```

---

# Reporting

Nagios XI can generate:

- Host Availability Reports
- Service Availability Reports
- Performance Reports
- Infrastructure Health Reports

These reports can be shared with clients and operations teams.

---

# Interview Questions and Answers

## What is Nagios XI?

Nagios XI is an enterprise monitoring solution used for monitoring servers, applications, network devices, services, and infrastructure components from a centralized dashboard.

---

## Why did you use Nagios XI?

We used Nagios XI to centrally monitor Linux servers, services, CPU utilization, memory usage, disk utilization, and application availability.

---

## What is NCPA?

NCPA (Nagios Cross Platform Agent) is a monitoring agent installed on monitored hosts that securely communicates with Nagios XI over HTTPS.

---

## Which Port Does NCPA Use?

```text
TCP 5693
```

---

## How Does Nagios XI Communicate with Servers?

Nagios XI communicates with NCPA agents using:

```text
HTTPS + Token Authentication
```

---

## What Metrics Did You Monitor?

- CPU Utilization
- Memory Usage
- Swap Usage
- Disk Utilization
- Host Availability
- Service Status
- Process Monitoring

---

## How Did You Validate Alerting?

We intentionally stopped monitored services and NCPA agents to generate alerts and verify monitoring functionality.

---

## Real-Time Interview Answer

"I deployed Nagios XI on a dedicated Oracle Linux server and configured NCPA agents on Linux application servers. I established secure communication using token-based authentication over HTTPS on port 5693. I configured monitoring for CPU utilization, memory usage, disk utilization, service availability, and host health. To validate the monitoring setup, I performed practical tests by stopping services and NCPA agents, ensuring that alerts were generated correctly and recovered automatically after service restoration."




<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/10b66153-560a-4fcc-8720-1fed81303b00" />

<img width="1093" height="605" alt="image" src="https://github.com/user-attachments/assets/3c1ca1c5-86ef-4e07-a3a5-520f52cda2d1" />

<img width="1487" height="580" alt="image" src="https://github.com/user-attachments/assets/d2d02ea5-1c20-4c9a-ac62-6a64576716b2" />

<img width="1918" height="857" alt="image" src="https://github.com/user-attachments/assets/9b4a06bc-cbc0-416c-9313-3873cd240695" />

<img width="1490" height="803" alt="image" src="https://github.com/user-attachments/assets/0edf53cd-66bc-46f3-96e4-64407eed06cb" />
