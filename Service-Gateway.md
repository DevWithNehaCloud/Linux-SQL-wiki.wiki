## What is a Service Gateway?

A **Service Gateway** is a networking component in **Oracle Cloud Infrastructure (OCI)** that allows resources in your **Private Subnet** (such as a Private Compute Instance) to connect to OCI's public services (such as Object Storage, Autonomous Database, etc.).

The most important thing is that the traffic does **not** go over the Internet. All communication travels securely through Oracle's internal private backbone network.

## Why is a Service Gateway Important?

### Privacy & Security

If a Private Instance needs to read or write data to Object Storage, there is no need to use an Internet Gateway or NAT Gateway. This prevents the data from being exposed to the public internet.

### Free of Cost

There is no additional charge for using a Service Gateway in OCI.

## Practical Overview

In this practical, we will demonstrate how to access a file stored in **OCI Object Storage** from a **Private Instance** using a **Service Gateway**, without using any Public Instance, Internet Gateway, or direct internet connectivity.

The objective is to verify that a Private Instance can securely access an Object Storage bucket through OCI's internal private backbone network. We will use the file uploaded to the bucket and access it from the Private Instance to confirm that the communication is happening through the **Service Gateway** rather than the public internet.

This practical showcases how OCI enables secure and private access to Object Storage resources from a Private Subnet while keeping the instance completely isolated from public internet exposure.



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

Note:- I have created one private instance and one bastion service not a public jump server.

<img width="1585" height="507" alt="image" src="https://github.com/user-attachments/assets/e0e2a443-6992-4e36-9062-99f99cf3427f" />

<img width="1582" height="520" alt="image" src="https://github.com/user-attachments/assets/1d285645-895a-448d-8b00-5b9f21b494ef" />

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


### Step 1: Fill the Basic Host Settings

Open **PuTTY**.

In the left menu, click **Session** at the top.

On the right side, enter the following details:

- **Host Name (or IP address):** Enter the Bastion Endpoint Domain/IP (`ocid1.bastionsession...`) copied from the OCI command.
- **Port:** 22
- **Connection type:** SSH

### Step 2: Add the Private SSH Key (.ppk file)

In the left menu, click:

**Connection → SSH → Auth → Credentials**

Click the **Browse...** button next to **Private key file for authentication**.

Select your **Private Key** file (.ppk format).

> **Note:** If you have a `.key` or `.pem` file, you must first convert it to `.ppk` using **PuTTYgen**.

### Step 3: Configure Port Forwarding (SSH Tunnel)

In the left menu, click:

**Connection → SSH → Tunnels**

Enter the following details:

- **Source port:** 2222
- **Destination:** `<Private_Instance_IP>:22` (For example: `10.0.2.15:22`)

Keep the **Local** and **Auto** radio buttons selected.

Make sure to click the **Add** button!

(After clicking, you will see something like `L2222 10.0.x.x:22` appear in the box above.)

### Step 4: Open the Session

In the left menu, go back to **Session** at the top.

In **Saved Sessions**, enter any name (for example, `OCI-Bastion-Tunnel`) and click the **Save** button (so you don't have to configure it again every time).

Click the **Open** button.

If a security alert appears, click **Accept** / **Yes**.


> **Note:** After running the command, the terminal window may appear blank or frozen. This is expected and indicates that the SSH tunnel has been established successfully. Keep this terminal window open.


## ⚠️ Troubleshooting: OCI Bastion SSH Tunneling via PuTTY

### 1. Error: Server Refused Main Channel
* **Error:** `Server refused to open main channel: Administratively prohibited [Only "direct-tcpip" is accepted]`
* **Cause:** OCI Bastion Port Forwarding only supports background tunneling (`-N` mode) and blocks interactive terminal shells.
* **Fix:** In PuTTY, go to **Connection** $\rightarrow$ **SSH** $\rightarrow$ Check **"Don't start a shell or command at all"**.

### 2. Error: Missing Destination Port
* **Error:** `You need to specify a destination address in the form "host.name:port"`
* **Cause:** Port `:22` was omitted from the Destination IP address.
* **Fix:** In **Connection** $\rightarrow$ **SSH** $\rightarrow$ **Tunnels**, enter Destination as `<Private_IP>:22` (e.g., `10.0.0.182:22`) and click **Add**.

---

### Quick Connection Workflow
1. **Start Tunnel (PuTTY Window 1):** Host: `Bastion_Domain` | Port: `22` | Check *Don't start a shell* | Tunnel: `L2222 -> Private_IP:22` | Load `.ppk` key | **Open** *(Keep minimized)*.
2. **Access Private Instance (PuTTY Window 2):** Host: `127.0.0.1` | Port: `2222` | Load `.ppk` key | **Open** $\rightarrow$ Login as `opc`.

* **IP Version Selection:** In **Connection** $\rightarrow$ **SSH** $\rightarrow$ **Tunnels**, select the **IPv4** radio button before clicking **Add**.

3. You should now be logged in to the **Private Instance**.

### Step 5: Connect to the Private Instance

1. Open a **new PuTTY window**.
2. Enter the following details:

| Field | Value |
|---------|---------|
| **Host Name (or IP address)** | `127.0.0.1` |
| **Port** | `2222` |
| **Connection Type** | `SSH` |

3. Navigate to:

   **Connection → SSH → Auth → Credentials**

4. Browse and select the same **.ppk** private key file.
5. Click **Open**.
6. When prompted with:

```text
login as:
```

Enter:

```text
opc
```

7. Press **Enter**.

> You should now be successfully logged in to the **Private Instance** through the OCI Bastion SSH tunnel.

### Verification

After logging in, you can run the `curl` testing command from the private instance to verify Object Storage access through the Service Gateway.

> **Result:** You can now access the private instance securely and run the testing commands from **Step 5**, such as the `curl` command to verify Object Storage access through the Service Gateway.


<img width="1642" height="522" alt="image" src="https://github.com/user-attachments/assets/b08b9b4a-cb06-4bda-bdf5-7ba2587f7b5d" />


2. Verify that the instance does not have direct internet access by running:

```bash
ping google.com
```

<img width="727" height="127" alt="image" src="https://github.com/user-attachments/assets/2096cab4-04e0-4f31-9054-d646129b21a4" />


This should fail if there is no Internet Gateway or NAT Gateway configured.



### Generate a Pre-Authenticated Request (PAR)

Before testing the connectivity from the Private Instance, we need a secure way to access the file stored in Object Storage.

For this purpose, we create a **Pre-Authenticated Request (PAR)** for the uploaded file. A PAR generates a unique URL that allows access to a specific Object Storage object without requiring OCI authentication credentials.

In this practical, the PAR URL will be used from the **Private Instance** to download the file and verify that the request reaches Object Storage through the **Service Gateway**. This helps demonstrate that the file can be accessed securely from a Private Subnet without using a Public Instance or direct internet connectivity.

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



## I verified Service Gateway connectivity in two ways:

## 1. Using curl command
## 2. Using OCI CLI to access Object Storage from a private instance without any public IP."
below is using OCI CLI




### Step 4: Configure OCI CLI & API Key on the Private Instance

1. create bucket and upload sample.txt file.

<img width="1597" height="702" alt="image" src="https://github.com/user-attachments/assets/91f39afe-a828-435b-8507-03f931eda88f" />

### Copy the Compartment OCID

1. Navigate to **Identity & Security → Compartments**.
2. Copy the **OCID** of your compartment in which your bucket is created.
3. Save the OCID in a notepad or text file for later use.

### Step 2: VCN & Private Compute Instance Setup

#### VCN Verification

Ensure that a **Service Gateway** is configured in the VCN and that the **Private Subnet's Route Table** contains a route rule for the Service Gateway:

- **Destination Service:** All Services in the Region
- **Target:** Service Gateway

#### Create a Private Compute Instance

Create a compute instance (for example, `app-private-instance`) in the **Private Subnet**.

The instance should **not** have a Public IP address assigned.

All these steps we have already done for curl and par

### Step 3: Bastion Tunnel & Instance Access (PuTTY)

#### Create a Bastion Session

Create an **SSH Port Forwarding Session** in the OCI Bastion Service from the OCI Console.

#### PuTTY Window 1 (SSH Tunnel)

- **Host:** Bastion Domain / IP
- **Port:** 22

Navigate to:

**Connection → SSH**

- Check **"Don't start a shell or command at all"**

Navigate to:

**Connection → SSH → Tunnels**

- **Source Port:** 2222
- **Destination:** `<Private_Instance_IP>:22`
- Select **IPv4**
- Click **Add**

Click **Open** and minimize the window after the connection is established.

#### PuTTY Window 2 (Private Instance Terminal)

- **Host:** `opc@127.0.0.1`
- **Port:** `2222`



Follow the steps below inside **PuTTY Window 2 (Private Instance Terminal)**.

#### Install OCI CLI

## Service Gateway Access to Object Storage using OCI CLI

In this practical, we accessed an Object Storage bucket from a Private Instance using **two methods**:

1. **PAR (Pre-Authenticated Request) + curl**
2. **OCI CLI + API Key Authentication** *(This method is covered below)*

> **Note:** In this method, we did **not** use Dynamic Groups, IAM Policies, or Instance Principals. We used **OCI CLI with API Key Authentication**.

---

## Step 3: Verify Internet Connectivity for Private Instance

While installing OCI CLI, we found that the Private Instance did not have internet access.

### Issue Identified
- The subnet route table was pointing to an **Internet Gateway**.
- Internet Gateway cannot be used directly by a Private Instance.

### Fix Applied
- Removed the Internet Gateway route.
- Created and configured a **NAT Gateway**.
- Updated the Route Table to send outbound traffic through the NAT Gateway.

### Validation

```bash
curl -I https://yum.oracle.com
```

Expected Output:

```text
HTTP/1.1 200 OK
```

<img width="681" height="275" alt="image" src="https://github.com/user-attachments/assets/415fe761-1432-480c-881d-ceed55d0802a" />

---

## Step 4: Install OCI CLI on Private Instance

### Verify Python Installation

```bash
python3 --version
```

### Search OCI CLI Package

```bash
sudo dnf search oci
```

### Install OCI CLI

```bash
sudo dnf install -y python39-oci-cli
```

### Verify Installation

```bash
oci --version
```

<img width="520" height="77" alt="image" src="https://github.com/user-attachments/assets/34646ac6-0af0-453d-9746-ffb44092d6b0" />

---

## Step 5: Configure OCI CLI using API Key Authentication

Since Dynamic Groups and IAM Policies were not configured, we used API Key Authentication.

### Create OCI Configuration Directory

```bash
mkdir -p ~/.oci
chmod 700 ~/.oci
```

---

### Create API Key File

Create the PEM file:

```bash
vi ~/.oci/oci_api_key.pem
```

Copy and paste the complete content of the downloaded API Key:

```text
-----BEGIN PRIVATE KEY-----
...
-----END PRIVATE KEY-----
```

Set permissions:

```bash
chmod 600 ~/.oci/oci_api_key.pem
```

<img width="816" height="625" alt="image" src="https://github.com/user-attachments/assets/49a58da7-9c90-4d2d-8a0e-42f92037df11" />

---

### Create OCI CLI Config File

```bash
vi ~/.oci/config
```

Configuration:

```ini
[DEFAULT]
user=<USER_OCID>
fingerprint=<FINGERPRINT>
tenancy=<TENANCY_OCID>
region=us-ashburn-1
key_file=/home/opc/.oci/oci_api_key.pem
```

Set permissions:

```bash
chmod 600 ~/.oci/config
```

<img width="911" height="242" alt="image" src="https://github.com/user-attachments/assets/de0822be-e231-4ffe-a168-724fef5432ad" />

---

## Step 6: Validate OCI CLI Authentication

Run:

```bash
oci os ns get
```

Expected Output:

```json
{
  "data": "idmubuehmgd8"
}
```

This confirms:

- OCI CLI is configured correctly
- API Key authentication is working
- Object Storage service is reachable

<img width="1902" height="150" alt="image" src="https://github.com/user-attachments/assets/dc44bd36-dbbd-4dac-8151-00d8e34a7a86" />

---

## Step 7: Download Object from Object Storage Bucket

Download the sample file:

```bash
oci os object get \
-bn demo-service-gw-bucket \
--name sample.txt \
--file sample.txt
```

Expected Output:

```text
Downloading object [####################################] 100%
```

<img width="1922" height="151" alt="image" src="https://github.com/user-attachments/assets/95803cd1-1c6f-4be1-90f6-0db10902adb8" />


---

## Step 8: Verify Downloaded File

Display file content:

```bash
cat sample.txt
```

Output:

```text
hi this is the demo of accessing the object storage bucket file sample.txt using service gateway
```
<img width="967" height="72" alt="image" src="https://github.com/user-attachments/assets/813bc109-9086-4e8d-a619-d48203bee1cb" />

---

## Result

Successfully accessed an Object Storage bucket from a Private OCI Compute Instance using:

- OCI Bastion Service
- Private IP Connectivity
- NAT Gateway (for package installation)
- OCI CLI
- API Key Authentication
- Service Gateway

No Public IP was used on the Private Instance.

### Architecture Flow

```text
Laptop
   │
   ▼
OCI Bastion Service
   │
   ▼
Private Compute Instance
   │
   ▼
OCI CLI (API Key Authentication)
   │
   ▼
Service Gateway
   │
   ▼
Object Storage Bucket
```

<img width="967" height="72" alt="image" src="https://github.com/user-attachments/assets/5c1516c6-d34c-4c1a-8244-18a6f290fedb" />






I created an Object Storage bucket and uploaded a sample file. Then I connected to a private OCI compute instance through OCI Bastion Service. From the private instance, I configured OCI CLI and accessed the Object Storage bucket without using any public IP. Using OCI CLI, I downloaded the sample file from the bucket and verified its content. This confirmed that traffic was flowing privately through the OCI Service Gateway to Object Storage.

Interview Point
Instance Principal Authentication: Requires a Dynamic Group and appropriate IAM Policies. No API Key or configuration file is needed because the instance authenticates itself using its OCI identity.
API Key Authentication: Does not require a Dynamic Group or IAM Policies for instance authentication. However, it requires an API Signing Key (Private Key) and an OCI CLI configuration file (~/.oci/config) containing the User OCID, Tenancy OCID, Fingerprint, Region, and Key File path.


OCI CLI (Oracle Cloud Infrastructure Command Line Interface) is a command-line tool used to manage and automate OCI resources without using the OCI Console. It allows us to perform operations such as managing compute instances, networking, storage, IAM, and other OCI services through commands.

For authentication, OCI CLI supports multiple methods, including Instance Principal Authentication and API Key Authentication. In this practical, I used API Key Authentication, where I configured the OCI CLI using a private key and config file, and then accessed an Object Storage bucket from a private instance through a Service Gateway.



