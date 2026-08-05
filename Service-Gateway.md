1. create bucket

<img width="1590" height="407" alt="image" src="https://github.com/user-attachments/assets/9a777b51-9e07-433e-9b97-a9800a72b30e" />


2. Click on the created bucket and open it. In the Objects section, click the Upload button and upload a dummy text file (sample.txt).

<img width="1590" height="692" alt="image" src="https://github.com/user-attachments/assets/b14d54ab-4b77-4a55-aad6-a4c96c93f446" />

Step 2: Create a Service Gateway
1.Go to Networking → Virtual Cloud Networks (VCN) and select your VCN.
2. In the left menu, click Service Gateways.
3. Click Create Service Gateway.
Enter the following details:
Name: my-service-gateway
Services: Select All <Region> Services in Oracle Services Network (or OCI Object Storage).
4. Click Create Service Gateway to create the gateway.

<img width="1601" height="442" alt="image" src="https://github.com/user-attachments/assets/3977ef78-d747-4310-91d0-cd83d2abf816" />

<img width="1907" height="755" alt="image" src="https://github.com/user-attachments/assets/f89940cb-5dc0-46ab-9db8-24b377aed306" />

<img width="1582" height="432" alt="image" src="https://github.com/user-attachments/assets/4f86a4cd-3d0f-4444-949d-002dcc1bc94e" />


### Step 3: Update the Route Table of the Private Subnet

After creating the Service Gateway, the private instance must know where to send traffic destined for Object Storage.

1. Inside your VCN, click **Route Tables**.
2. Open the **Route Table** associated with your **Private Subnet**.
3. Click **Add Route Rules**.
4. Configure the route rule as follows:

| Field | Value |
|---------|---------|
| **Target Type** | Service Gateway |
| **Destination Service** | All `<Region>` Services in Oracle Services Network (or OCI Object Storage) |
| **Target** | Select your **my-service-gateway** |

5. Click **Add Route Rules** and save the changes.

<img width="1917" height="742" alt="image" src="https://github.com/user-attachments/assets/e100320d-00d1-4cfe-947b-dce11dcd298b" />


> **Note:** This route allows instances in the private subnet to access OCI services such as Object Storage through the Service Gateway without using the public internet.


### Step 4: Verify the Security List / Egress Rules

1. Open the **Security List** associated with your **Private Subnet**.
2. Check the **Outbound Rules (Egress Rules)**.
3. By default, an egress rule allowing traffic to **0.0.0.0/0** (all protocols and ports) is usually present.
4. If the default egress rule exists, no changes are required.

> **Note:** The egress rule allows the private instance to send outbound traffic to OCI services through the Service Gateway.

<img width="1582" height="406" alt="image" src="https://github.com/user-attachments/assets/143f4491-b560-4619-b5eb-5d1b1277c0fb" />

### Step 5: Testing & Practical Verification

Now, verify that the private instance can access Object Storage without using an Internet Gateway or Public IP.

1. Connect to the **Private Instance** using **OCI Bastion Service** or a **Public Jump Host**.

### Create a Bastion Session

1. In the OCI Console, navigate to **Identity & Security → Bastion** and select the appropriate compartment (for example, your Hub Network compartment).
2. Click on your **Bastion Service**.
3. Click **Create Session**.
4. Configure the session with the following details:

| Field | Value |
|---------|---------|
| **Session Type** | SSH Managed Access |
| **Username** | `opc` |
| **Target Instance** | Select your newly created Private Instance |
| **Add SSH Key** | Upload or paste your laptop's Public Key (`.pub` file) |

5. Click **Create Session**.

> **Note:** OCI Bastion provides secure SSH access to private instances without requiring a public IP address or a jump host server.

<img width="1585" height="477" alt="image" src="https://github.com/user-attachments/assets/8bd7b392-d209-4aad-b5f8-a2f2ee16531a" />

<img width="1916" height="796" alt="image" src="https://github.com/user-attachments/assets/7c783598-df52-40ef-a15f-7e69a8065a33" />

<img width="1917" height="107" alt="image" src="https://github.com/user-attachments/assets/04cea41e-dc0e-4914-937b-a9f05b8e4926" />

to resolve this first go to your private instance click on Management tab scroll down for Oracle Cloud Agent and enable bastion session by click on three dots.

<img width="1712" height="802" alt="image" src="https://github.com/user-attachments/assets/6dbc62fc-9ea2-47bd-8d46-7707829e1ee9" />

It has been enabled now but plugin is still not present

<img width="1546" height="111" alt="image" src="https://github.com/user-attachments/assets/ccee660b-e2a9-42df-9fee-136d27c4e463" />

so now we will go for another option

### Create an SSH Port Forwarding Session

You can establish connectivity using an **SSH Port Forwarding Session** without waiting for the Bastion Agent plugin to become active. This method does not require the Bastion Agent plugin on the target instance.

#### Step 1: Create an SSH Port Forwarding Session

1. Navigate to the **Bastion** page in the OCI Console.
2. Click **Create Session**.
3. Configure the session with the following details:

| Field | Value |
|---------|---------|
| **Session Type** | SSH Port Forwarding Session |
| **Target IP Address** | Enter the Private IP Address of your Private Instance (e.g., `10.0.x.x`) | OR name of your private instance |
| **Port** | `22` |
| **Public SSH Key** | Upload or paste your Public SSH Key (`.pub` file) |

4. Click **Create Session**.

> **Note:** This method allows you to securely connect to a private instance through OCI Bastion without requiring a public IP address or the Bastion Agent plugin.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/166c3d5f-2f7f-4504-9424-1b20f77974c8" />

<img width="1591" height="603" alt="image" src="https://github.com/user-attachments/assets/5112938c-5728-4b27-ad12-e74e2c2f3045" />

### Step 2: Run the SSH Tunnel Command

1. Once the Bastion session becomes **Active**, click the **three-dot (⋮) menu** and select **Copy SSH Command**.

<img width="1586" height="425" alt="image" src="https://github.com/user-attachments/assets/4c44cda2-c2ed-48a2-8a93-93869629ae90" />

2. The copied command will contain two placeholders:
   - `<privateKey>`
   - `<localPort>`
3. Open a **Terminal** (Linux/macOS) or **PowerShell** (Windows) on your laptop.
4. Replace the placeholders as follows:
   - **`<privateKey>`** → Path to your private SSH key (for example, `~/.ssh/id_rsa`)
   - **`<localPort>`** → Any available local port (for example, `2222`)
5. Run the modified command.

**Example:**

```bash
ssh -i ~/.ssh/id_rsa -N -L 2222:10.0.2.15:22 -p 22 ocid1.bastionsession.oc1.iad...
```

> **Note:** After running the command, the terminal window may appear blank or frozen. This is expected and indicates that the SSH tunnel has been established successfully. Keep this terminal window open.

---

### Step 3: SSH Login to the Private Instance

1. Open a **new Terminal** or **PowerShell** window on your laptop.
2. Connect to the private instance through the local SSH tunnel using the following command:

```bash
ssh -i ~/.ssh/id_rsa -p 2222 opc@127.0.0.1
```

3. You should now be logged in to the **Private Instance**.

> **Result:** You can now access the private instance securely and run the testing commands from **Step 5**, such as the `curl` command to verify Object Storage access through the Service Gateway.


<img width="1642" height="522" alt="image" src="https://github.com/user-attachments/assets/b08b9b4a-cb06-4bda-bdf5-7ba2587f7b5d" />






2. Verify that the instance does not have direct internet access by running:

```bash
ping google.com
```

<img width="727" height="127" alt="image" src="https://github.com/user-attachments/assets/2096cab4-04e0-4f31-9054-d646129b21a4" />


This should fail if there is no Internet Gateway or NAT Gateway configured.

Note:- I have created one private instance and one bastion service.

<img width="1585" height="507" alt="image" src="https://github.com/user-attachments/assets/e0e2a443-6992-4e36-9062-99f99cf3427f" />

<img width="1582" height="520" alt="image" src="https://github.com/user-attachments/assets/1d285645-895a-448d-8b00-5b9f21b494ef" />


### Method A: Using a Pre-Authenticated Request (Easiest)

1. In the OCI Console, navigate to your **Object Storage Bucket**.
2. Click the **three dots (...)** next to `sample.txt`.
3. Select **Create Pre-Authenticated Request**.
4. Create the request and copy the generated **Access URL**.

<img width="1596" height="722" alt="image" src="https://github.com/user-attachments/assets/45fa2492-c861-48c9-a6ac-e7504b3b2461" />

<img width="1917" height="780" alt="image" src="https://github.com/user-attachments/assets/e0c0acf4-60a1-4ec4-a3cb-5315db99f3d4" />

<img width="1532" height="729" alt="image" src="https://github.com/user-attachments/assets/20ba6992-f099-46cc-80f5-a78a12840f39" />


5. On the private instance, run:

```bash
curl -O "<Your_Pre_Authenticated_URL>"
```
<img width="997" height="191" alt="image" src="https://github.com/user-attachments/assets/43ee6ab0-23bf-4e82-8e31-61fb4c128140" />



6. Verify that the file has been downloaded:

```bash
ls -l sample.txt
```
```bash
cat sample.txt
```
<img width="1315" height="125" alt="image" src="https://github.com/user-attachments/assets/98b74e54-d972-400d-836e-7873e56bade4" />


> **Expected Result:** The file downloads successfully even though the instance has no public internet access. The traffic is routed through the **Service Gateway** over OCI's internal backbone network to reach Object Storage.
