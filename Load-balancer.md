# 🚀 OCI Load Balancer: Architecture, Key Concepts & Hands-On Implementation Guide

## 1. Overview: OCI Load Balancers
Oracle Cloud Infrastructure (OCI) offers two primary types of load balancers designed to handle different routing layers and traffic requirements:

| Metric / Feature | OCI Load Balancer (LB) | OCI Network Load Balancer (NLB) |
| :--- | :--- | :--- |
| **OSI Model Layer** | **Layer 7** (Application Layer) | **Layer 4** (Transport Layer) |
| **Industry Term** | Application Load Balancer (ALB) | Network Load Balancer (NLB) |
| **Traffic Handling** | Evaluates HTTP, HTTPS, HTTP/2 headers, cookies, and URLs | Evaluates raw TCP, UDP, ICMP protocols based on IP & Port |
| **Latency & Features**| Supports SSL Offloading, Cookie Persistence, and Path Routing | Ultra-low latency, non-HTTP high-throughput performance |
| **Primary Use Cases** | Web Applications, REST APIs, Microservices | Real-time Streaming, Gaming servers, Non-HTTP protocols |

---

## 2. Core Components of OCI Load Balancer

* **Load Balancer Instance:** The front-facing entry point that manages incoming client connections.
* **Listener:** A process that checks for incoming connection requests on a specified protocol (e.g., HTTP/HTTPS) and port (e.g., Port 80/443).
* **Backend Set:** A logical entity that contains a collection of backend servers, a Load Balancing Policy, and a Health Check Policy.
* **Backend:** A Compute Instance assigned to a Backend Set to process incoming application traffic.
* **Key Difference — Listener vs. Backend Set:**
  * **Listener:** Acts as the *receiver* inspecting traffic entering from the outside world.
  * **Backend Set:** Acts as the *distributor* managing internal traffic distribution and continuous instance health monitoring.

---

## 3. Public IP Options: Ephemeral vs. Reserved IP

* **Ephemeral IP Address:**
  * A temporary public IP allocated dynamically by OCI.
  * Remains attached while the Load Balancer exists, but gets released back to the OCI pool if the resource is terminated.
  * **Best For:** Development, testing, and short-term lab environments.
* **Reserved IP Address:**
  * A persistent, static public IP address provisioned in your OCI tenancy.
  * Remains reserved in your account even if the Load Balancer is deleted.
  * **Best For:** Production environments requiring stable DNS domain mappings.

---

## 4. Load Balancing Policies

1. **Weighted Round Robin (Default & Most Popular):**
   * **Mechanism:** Distributes incoming requests sequentially across healthy backend instances.
   * **Best For:** Instances with identical processing capacities. *Industry standard for web servers.*
2. **IP Hash:**
   * **Mechanism:** Hashes the client's source IP address to consistently route requests from a specific user to the same backend server.
   * **Best For:** Maintaining stateful application sessions (e.g., e-commerce shopping carts).
3. **Least Connections:**
   * **Mechanism:** Routes new incoming traffic to the backend server handling the fewest active connections.
   * **Best For:** Workloads with varying request processing times (e.g., heavy file uploads/downloads).

---

## 5. Health Checks & SSL/TLS Management

### Continuous Health Check Policy
The Health Check is an automated background process. The Load Balancer periodically sends ping probes (e.g., every 10 seconds) to backend instances. If an instance fails to return a `200 OK` HTTP status code, it is marked as **Critical/Unhealthy**, and the Load Balancer automatically diverts traffic away from it.

### SSL / TLS Certificates Overview
* **Purpose:** Encrypts communication between clients and the Load Balancer (HTTPS on Port 443).
* **Configuration Steps:**
  1. Import or generate an SSL Certificate and Private Key in the OCI Console under **Certificates**.
  2. Update the Load Balancer **Listener** to use Protocol `HTTPS (443)`.
  3. Attach the uploaded certificate to enable SSL Offloading / Termination.

---

# 🛠️ Steps

## Step 1: Provisioning Compute Instances (Web Servers)

1. **Create Web-Server-1:**
   * **Name:** `Web-Server-1`
   * **OS:** Oracle Linux
   * **Subnet:** Private Subnet and give the CIDR range of public subnet where your Load balancer is created ex. 10.0.1.0/24
   * **Cloud-Init Script (User Data):**
     ```bash
     #!/bin/bash
     sudo dnf install -y httpd
     sudo systemctl enable --now httpd
     sudo firewall-cmd --permanent --add-service=http
     sudo firewall-cmd --reload
     echo "<h1>Welcome to Web-Server-1</h1>" | sudo tee /var/www/html/index.html
     ```

2. **Create Web-Server-2:**
   * **Name:** `Web-Server-2`
   * **OS:** Oracle Linux
   * **Subnet:** Private Subnet and give the CIDR range of public subnet where your Load balancer is created ex. 10.0.1.0/24
   * **Cloud-Init Script (User Data):**
     ```bash
     #!/bin/bash
     sudo dnf install -y httpd
     sudo systemctl enable --now httpd
     sudo firewall-cmd --permanent --add-service=http
     sudo firewall-cmd --reload
     echo "<h1>Welcome to Web-Server-2</h1>" | sudo tee /var/www/html/index.html
     ```

3. **Configure Network Ingress Security Rules:**
   * Navigate to VCN Security List (`hub-public-security-list`).
   * Add **Ingress Rule**:
     * **Source CIDR:** `0.0.0.0/0`
     * **IP Protocol:** `TCP`
     * **Destination Port:** `80`

4. **Execute OS Firewall Rules (SSH into both instances):**
   ```bash
   sudo systemctl start firewalld
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --reload
   sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
   sudo systemctl restart httpd












1. create 2 VMs in private subnet with paste cloud-init-script option

### Advanced Options (Auto Web Server Setup via Cloud-Init)

1. Scroll down and click **Show Advanced Options**.

2. Open the **Management** tab.

3. In the **User Data** section, select **Paste Cloud-Init Script**.

4. Paste the following code in the text box. This script will automatically install and start the **Apache HTTP Server** during instance provisioning.

```bash
#!/bin/bash
# Update and Install Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# Firewall rule to allow Port 80
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Custom Index Page
echo "<h1>Welcome to Web-Server-1</h1>" | sudo tee /var/www/html/index.html

```
<img width="1916" height="772" alt="image" src="https://github.com/user-attachments/assets/4551da03-d8a6-4f73-8d9a-810bf6ed8a76" />

<img width="1601" height="566" alt="image" src="https://github.com/user-attachments/assets/64e18c73-0c96-41f9-bcb1-1fccefb28e20" />

### Step 4: Verify VCN Security List (Important Rule)

After both instances are created, ensure that HTTP traffic on **Port 80** is allowed in the Security List.

1. Navigate to **Networking → Virtual Cloud Networks (VCN)**.
2. Click on your **VCN** and then select the **Public Subnet**.
3. Open **Security Lists** and click the **Default Security List**.
4. Click **Add Ingress Rules** and configure the following:

| Field | Value |
|---------|---------|
| Source Type | CIDR |
| Source CIDR | 0.0.0.0/0 |
| IP Protocol | TCP |
| Destination Port Range | 80 |

5. Click **Add Ingress Rules** and save the changes.

<img width="1906" height="732" alt="image" src="https://github.com/user-attachments/assets/d34500f8-19a2-418a-93d0-ccb79399bdb6" />

---

### Step 5: Verify the Web Servers

1. Copy the **Public IP Address** of each instance.
2. Open each IP address in a new browser tab.

Expected results:

- **1st Instance:** `Welcome to Web-Server-1`
- **2nd Instance:** `Welcome to Web-Server-2`




Once both web pages are accessible from the browser, your web servers are successfully running and are fully ready to be added to the **Load Balancer Backend Set**.

<img width="1597" height="792" alt="image" src="https://github.com/user-attachments/assets/fd17493e-82c5-4327-87d2-70abd666a6bb" />

## Step 2: Creating OCI Load Balancer

1. **OCI Console Navigation:** Go to **Networking** → **Load Balancers** → Click **Create Load Balancer**.
2. **Type:** Select **Load Balancer** (Layer 7).
3. **Basic Details:**
   * **Name:** `Demo-LB`
   * **Visibility:** Public
   * **IP Type:** Ephemeral IP
   * **Shape:** Flexible (Min/Max: 10 Mbps)
   * **VCN & Subnet:** Select your VCN and Public Subnet.
4. **Configure Backend Set:**
   * **Policy:** Weighted Round Robin
   * **Backends:** Add `Web-Server-1` and `Web-Server-2` (Port `80`).
   * **Health Check Policy:**
     * **Protocol:** HTTP
     * **Port:** 80
     * **URL Path:** `/`
     * **Status Code:** 200
     * **Interval:** 10000 ms (10 seconds)
   * **Session Persistence:** Disabled
5. **Configure Listener:**
   * **Name:** `HTTP-Listener`
   * **Protocol:** HTTP
   * **Port:** 80
6. **Submit:** Keep log defaults and click **Submit**.

---

<img width="1590" height="592" alt="image" src="https://github.com/user-attachments/assets/9337a60d-24a5-413e-b6f7-3e2db341b109" />


## Step 3: Live Verification & Health Check Testing

1. **Verify Round-Robin Traffic Distribution:**
   * Copy the Public IP of the Load Balancer (e.g., `129.158.199.8`).
   * Open an Incognito Window (`Ctrl+Shift+N`) and navigate to `http://129.158.199.8`.
   * **First Request:** Displays `Welcome to Web-Server-1`
   * **Second Request / New Incognito Session:** Displays `Welcome to Web-Server-2`
   * *Conclusion:* Load balancing algorithm is actively rotating incoming traffic.

 
## 🔥 Live Health Check Failure Demonstration in OCI Load Balancer

The best way to understand how a **Health Check** works is to simulate a backend server failure and observe how the Load Balancer automatically reacts.

### Step 1: Stop Apache on Web-Server-1

Log in to **Web-Server-1** and stop the Apache service:

```bash
sudo systemctl stop httpd
```

### Step 2: Monitor Backend Health Status

Navigate to:

**OCI Console → Networking → Load Balancers → Backend Sets**

Refresh the page and wait for the next health check cycle.

Within **10–20 seconds**, the Load Balancer health check will detect that Web-Server-1 is no longer responding.

You will see:

- **OK: 1**
- **Critical: 1**

<img width="1606" height="787" alt="image" src="https://github.com/user-attachments/assets/1fa2e07e-4dd1-495f-94a2-e27544fcf558" />

This indicates:

- One backend server is healthy.
- One backend server is unhealthy and removed from traffic rotation.

### Step 3: Verify Automatic Traffic Failover

Open the **Load Balancer Public IP Address** in your browser and refresh multiple times.

Since Web-Server-1 is unhealthy, the Load Balancer will automatically stop sending traffic to it and route all requests to **Web-Server-2**.

✅ No manual intervention is required.

✅ Users continue accessing the application without interruption.

### Step 4: Recover the Failed Server

Start the Apache service again on Web-Server-1:

```bash
sudo systemctl start httpd
```

### Step 5: Verify Health Recovery

Return to the Backend Sets page and refresh after a few seconds.

The Health Check will detect that Web-Server-1 is responding again.

You should now see:

- **OK: 2**
- **Critical: 0**

<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/0180e34d-65b9-46ae-a34c-005b5a917f38" />


The Load Balancer automatically detects recovery (**`OK: 2`**) and resumes normal round-robin distribution.



This means:

- Both backend servers are healthy.
- Traffic will again be distributed across both servers according to the configured load balancing policy.

---

## What Happened Behind the Scenes?

1. OCI Load Balancer continuously sends health check requests to each backend server.
2. When Web-Server-1 stopped responding, the Health Check marked it as **Critical (Unhealthy)**.
3. The Load Balancer immediately removed it from the traffic pool.
4. All incoming requests were redirected to the remaining healthy backend server.
5. Once the Apache service was restarted, the Health Check detected recovery.
6. The backend was automatically added back to the traffic pool.

---
what happen if i will stop httpd service from both the instances(backend VMs)

I ran this command in both the servers in putty

~~~
sudo systemctl stop httpd

~~~

Now checking the load balancer backend health in OCI console

<img width="1602" height="752" alt="image" src="https://github.com/user-attachments/assets/f8058da6-47b4-4e9e-b109-e8bb40e4cf18" />


checkin in browser using public IP of load balancer then getting the below error

<img width="1917" height="461" alt="image" src="https://github.com/user-attachments/assets/6239e4f7-ba6d-4844-916f-371a0d649f6c" />



## Key Learning

Health Checks provide **High Availability (HA)** by continuously monitoring backend servers and ensuring that traffic is sent only to healthy instances. This automatic failover mechanism helps prevent downtime and improves application reliability.


### 🏛️ Standard Real-World Architecture (Best Practice)

| Component | Subnet Type | Reason |
| :--- | :--- | :--- |
| **Load Balancer** | **Public Subnet** | It needs to receive direct user traffic from the internet on its Public IP. |
| **Web-Server-1 & 2** | **Private Subnet** | To prevent direct internet access to these servers. They only receive traffic forwarded by the Load Balancer. |

---

### 🛡️ Traffic Flow in a Private Subnet Architecture

1. **User Request:** The client accesses the Public Load Balancer (`Public Subnet`) over the internet.
2. **Internal Routing:** The Load Balancer forwards the request to the internal **Private IP** of `Web-Server-1` or `Web-Server-2` running inside the **Private Subnet**.
3. **Security Configuration:** The Security List / NSG of the Private Subnet enforces strict access control:
   * **Ingress Rule:** Traffic is **only allowed from the Load Balancer's Subnet / IP CIDR range**, NOT from `0.0.0.0/0`.


## Recommended Production Architecture

- **Load Balancer** → Deployed in a **Public Subnet**
- **Backend Web Servers** → Deployed in **Private Subnets**
- **Health Checks** → Performed using the backend servers' **Private IP Addresses**
- **Backend Communication** → The Load Balancer communicates with backend servers over the private network

### Architecture Flow

```text
Internet
    │
    ▼
Load Balancer (Public Subnet)
    │
    ├── Web-Server-1 (Private Subnet)
    └── Web-Server-2 (Private Subnet)
```

### Why is this a Best Practice?

- Backend servers are not directly exposed to the internet.
- Only the Load Balancer has a public endpoint.
- Reduces the attack surface and improves security.
- Backend communication stays within the VCN using private IP addresses.
- Commonly used in production environments for high availability and secure application access.









