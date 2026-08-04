1. create 2 VMs in public subnet with paste cloud-init-script option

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

Within **10–20 seconds**, the Load Balancer health check will detect that Web-Server-2 is no longer responding.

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

## Key Learning

Health Checks provide **High Availability (HA)** by continuously monitoring backend servers and ensuring that traffic is sent only to healthy instances. This automatic failover mechanism helps prevent downtime and improves application reliability.










