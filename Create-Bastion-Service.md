# 🛡️ OCI Bastion Service Overview & Deep Dive

## 📑 What is OCI Bastion Service?

**OCI Bastion Service** is a fully managed, private, and highly secure cloud service provided by Oracle Cloud Infrastructure. It acts as a **jump server** or **security gateway** that allows authorized users to securely connect to private cloud resources (like Private VMs, Autonomous Databases, or OKE Clusters) that do not have a public IP address and cannot be accessed directly from the public internet.

---

## 💡 Why Do We Need a Bastion Service? (The Problem vs. The Solution)

### ❌ The Traditional (Unsecure) Approach:
* Assigning a **Public IP** to private servers or leaving **SSH (Port 22)** exposed to the internet makes servers vulnerable to brute-force attacks, port scanning, and unauthorized access.

### ❌ Traditional Self-Managed Bastion Host:
* Running a dedicated Linux VM as a jump box requires continuous patching, OS updates, firewall management, and adds compute cost.

### ✅ OCI Managed Bastion Service (The Best Practice):
* **Zero Infrastructure Overhead:** Fully managed by Oracle (serverless architecture).
* **High Security:** No public IP needed on target instances.
* **Time-Bound Access:** Sessions automatically expire after a defined period (Time-To-Live / TTL).
* **Cost Effective:** Completely free to use in OCI.

---

## ⚙️ How OCI Bastion Service Works (Architecture & Flow)

```text
[ User / Local Machine (PuTTY) ]
             │
             │ (Port 22 / SSH Tunnel via Localhost:2222)
             ▼
    ┌─────────────────┐
    │   OCI Bastion   │ ◄── (Public Endpoint with IAM & TTL Security)
    └────────┬────────┘
             │
             │ (Private VCN Routing via Security List Port 22)
             ▼
┌───────────────────────────┐
│ Private Subnet Instance   │ (No Public IP)
│ (e.g., 10.0.0.219:22)     │
└───────────────────────────┘
```

1. **User Authentication:** User authenticates via SSH Public Key and OCI Identity Policies.
2. **Tunnel Creation:** Bastion service creates a secure SSH port-forwarding channel (`direct-tcpip`).
3. **Internal Routing:** Bastion forwards local traffic (`127.0.0.1:2222`) directly to the target Private IP (`10.0.0.x:22`) through internal VCN routing.

---

## 🔑 Key Concepts & Types of Bastion Sessions

OCI Bastion supports two main types of SSH sessions:

| Session Type | Description | Primary Use Case |
| :--- | :--- | :--- |
| **Managed SSH Session** | Installs an OCI Agent on the target VM to directly open a shell connection. | Direct SSH terminal access without manual port forwarding. |
| **Port Forwarding Session** | Creates an SSH tunnel between your local machine and the private target resource. | Securely accessing Private VMs, Private Databases, or Web Consoles via `localhost`. |

---

## 🎙️ How to Explain OCI Bastion in an Interview (Quick Pitch)

> *"In cloud infrastructure security best practices, private resources like database servers and application VMs should never be exposed to the public internet. To manage these resources, we use OCI Bastion Service.*
>
> *It provides time-limited, identity-backed SSH access to private instances without requiring public IPs. During my lab, I configured a **Port Forwarding Bastion Session**, established an SSH Tunnel using PuTTY mapped to `localhost:2222`, and securely accessed an Oracle Linux VM in a Private Subnet to verify system health and deploy web services."*

---

## 🛠️ Security Best Practices Summary
* **Least Privilege:** Restrict Bastion creation using OCI IAM policies.
* **Minimal TTL:** Set session TTL to only as long as needed (e.g., 1–3 hours).
* **Ingress Control:** In the Private Subnet Security List, allow SSH traffic (Port 22) **only** from the Bastion Subnet CIDR.


## STEPS
1. Create private instance in private subnet in my ex. I have created in hub_network_compartment

<img width="1605" height="612" alt="image" src="https://github.com/user-attachments/assets/ea5f7f81-897e-4a64-a838-139d2125ce59" />

2. select your vcn then click on tab subnet click on private subnet click on security tab and click on hub-private-security-list

<img width="1592" height="732" alt="image" src="https://github.com/user-attachments/assets/dab8b434-3ac1-40da-9f42-1c242bb7679b" />

click on security rules and add ingress and outgress rule

for port 22 give the cidr of your VCN

<img width="1657" height="783" alt="image" src="https://github.com/user-attachments/assets/e2e6fde5-78dc-4b7e-aa8e-d2bdf39f52c8" />


3. Create bastion service Identity&Security-click on -Bastion

<img width="1906" height="772" alt="image" src="https://github.com/user-attachments/assets/92cb3e5b-cd15-4647-a95f-e466675c945d" />

<img width="1592" height="450" alt="image" src="https://github.com/user-attachments/assets/901e0b09-0057-4c7f-81c1-8fb53efa9113" />

select your vcn and private subnet and in cidr block allowlist add 0.0.0.0/0 no other things need to enable. click on create bastion

<img width="1915" height="757" alt="image" src="https://github.com/user-attachments/assets/8d90809f-7945-48cc-afff-a4adb24f1a32" />

<img width="1602" height="605" alt="image" src="https://github.com/user-attachments/assets/8e49b2fd-4998-468a-a3ef-456252be957f" />

4. Create Bastion session

click on your bastion service

<img width="1580" height="610" alt="image" src="https://github.com/user-attachments/assets/6825bc3f-bee0-409a-a8bc-c221169e5693" />

go to session tab click on create session

<img width="1595" height="687" alt="image" src="https://github.com/user-attachments/assets/ca0d6d7d-0ddf-4b51-aa4a-9c72a040e6f9" />

Session Type: SSH Port Forwarding Session

Session Name: putty-session

Connect to Target Host Using: IP Address

IP Address: Private IP of your Private VM (ex. 10.0.1.x)

Port: 22

Add SSH Key: upload Public Key (.pub file) upload or paste I have uploaded

then click on Create Session

<img width="1912" height="625" alt="image" src="https://github.com/user-attachments/assets/76a79e7c-4063-402a-be9a-40c28d042f4d" />

<img width="1912" height="362" alt="image" src="https://github.com/user-attachments/assets/6c2ea7e4-7a5f-44fc-9fdb-e2480a0ffcfa" />

Now Session has been created, copy the SSH command

<img width="1602" height="742" alt="image" src="https://github.com/user-attachments/assets/db4b5f05-3d34-4032-841d-ccda0dffa88b" />

5. Now open putty in your system

1. Session Tab (Host Name and Port):
   When you open PuTTY, the very first page displayed will be the Session page.

Host Name (or IP address): Here, enter the complete long address starting with ocid1.bastion-session... from the command you copied (without quotes).

Port: Keep it as 22.

2. Auth Tab (Attach the Private Key .ppk):
   Go to the left-side menu: Connection > SSH > Auth > Credentials.

Click the Browse button next to Private key file for authentication.

Select your downloaded .ppk file.

3. Tunnels Tab (Set Up Port Forwarding):
   Go to the left-side menu: Connection > SSH > Tunnels.

Source port: Type 2222 here (this will be your local port).

Destination: Enter your Private VM's IP and Port here, for example: 10.0.1.x:22 (enter your VM's actual Private IP).

Click the Add button. You should see L2222 10.0.1.x:22 displayed in the box above.

4. Connect (Open):
   Go back to the Session tab at the top.

In Saved Sessions, enter the name: oci-bastion-tunnel and click Save (so that you do not have to type all of this again next time).

Now click Open at the bottom!

As soon as you click Open, a black terminal window will open. Keep it open (do not close it, as that is your tunnel).


<img width="592" height="536" alt="image" src="https://github.com/user-attachments/assets/9329836f-23ae-4957-b395-1ff3b00dba7d" />

<img width="592" height="540" alt="image" src="https://github.com/user-attachments/assets/b2d2e4fb-f0c3-4ef6-a4aa-183d7014216d" />

after click on add button it will look like 

<img width="597" height="532" alt="image" src="https://github.com/user-attachments/assets/ce20fb51-a0d7-4c58-b3da-48e9f0e9807c" />

click on save

<img width="599" height="537" alt="image" src="https://github.com/user-attachments/assets/61690267-f136-4b40-ae49-e4df9d7818ea" />

Now click on open 

<img width="602" height="538" alt="image" src="https://github.com/user-attachments/assets/bdea52a7-ca98-48a5-88d2-89cbe95230d0" />

click on Accept

<img width="827" height="590" alt="image" src="https://github.com/user-attachments/assets/2f4f1b3b-d8a4-435d-bd26-2583deffa877" />

this error will come

<img width="1066" height="517" alt="image" src="https://github.com/user-attachments/assets/c18f6934-1ba2-4d2c-b31d-b7a783db1839" />

This error is completely normal, so don't worry! It means that the Bastion service has connected successfully, but it is not allowing you to open a direct shell (command prompt) because we created a Port Forwarding Session.

OCI Bastion works only as a tunnel (bridge), so it accepts only "direct-tcpip" connections.

To fix this, you only need to change one small setting in PuTTY:

Click OK on the PuTTY Fatal Error pop-up and close it. Then reopen PuTTY (or load your saved bastion-tunnel session).

Go to the left-side menu: Connection > SSH (Note: Do not go inside any SSH sub-menu; click directly on the main SSH menu item).

On the right side, you will see a checkbox named "Don't start a shell or command at all".

Check that box.

(This setting tells PuTTY not to open a terminal shell on the Bastion host and to keep only the tunnel active.)

Now go back to the Session tab at the top of the left menu and click Save so that this setting is saved.

Finally, click Open!


<img width="600" height="542" alt="image" src="https://github.com/user-attachments/assets/b31268d9-1194-4175-9a3f-d6ba58fd20e8" />

again click on session and click on save

<img width="601" height="546" alt="image" src="https://github.com/user-attachments/assets/1d261402-907b-41f3-9181-52d54a8b19a2" />

Now click on Open

<img width="606" height="542" alt="image" src="https://github.com/user-attachments/assets/c470ad24-dbdc-4b3b-b5c6-e5569ec8ab87" />

Now without error putty screen is open

<img width="807" height="516" alt="image" src="https://github.com/user-attachments/assets/127fd392-0eb5-4ec4-8c3d-15098bb051c6" />

Next Step:

This time, the black PuTTY window will remain open without any errors (you will not be able to type anything in it; it will simply keep the tunnel running in the background).

Now, open a second (new) PuTTY window:


Host Name: opc@localhost (या opc@127.0.0.1)

Port: 2222

Auth (Credentials): attach your .ppk file

click on Open!

Now you will enter to your private VM

<img width="581" height="540" alt="image" src="https://github.com/user-attachments/assets/3fe22177-61ef-47d5-898a-eec795c0659b" />

after attaching .ppk file by clicking on auth-credentials, 

click on seesion give name and click on save

<img width="602" height="541" alt="image" src="https://github.com/user-attachments/assets/5bd81499-6f4c-49de-b57b-d227a8ac8b60" />

Now click on open

<img width="601" height="542" alt="image" src="https://github.com/user-attachments/assets/9555e4a5-f209-4c45-aa26-36595b1eab14" />

If you encounter the same error again, follow these steps:

2. Force IPv4 in PuTTY (Loopback Conflict)

Sometimes, on Windows, PuTTY tries to use IPv6 for 127.0.0.1, which can cause the connection to port 2222 to be refused.

To fix this:

Open a second PuTTY window.

Host Name: opc@127.0.0.1

Port: 2222

Go to the left-side menu: Connection > SSH > Tunnels.

At the bottom, you will see radio button options. Select the IPv4 radio button (this will bypass IPv6).

Go to Connection > SSH > Auth > Credentials and attach your .ppk file.

Click Open.

<img width="587" height="542" alt="image" src="https://github.com/user-attachments/assets/c74fbc92-6e1a-4ce2-8c05-91862893c6c6" />

<img width="597" height="545" alt="image" src="https://github.com/user-attachments/assets/29001202-f586-443e-950e-f15bb02eccf3" />

Now you are connected to your Private VM without using any Public IP.


<img width="821" height="517" alt="image" src="https://github.com/user-attachments/assets/03ea26a2-b5ad-4703-a070-c0f84bdb4600" />

<img width="1656" height="517" alt="image" src="https://github.com/user-attachments/assets/34f6205e-b501-43cd-90f0-408b9a7d56fc" />

Now run some commands  in your private VM

<img width="1207" height="530" alt="image" src="https://github.com/user-attachments/assets/6cffb2d5-0b7c-4193-a7ce-99afde74b2ae" />

to check you private IP of your private vm 

<img width="387" height="51" alt="image" src="https://github.com/user-attachments/assets/f1fd7acd-f3f6-46c0-9726-e10ffaa1bac8" />


# 🌐 Contextual Overview: Why NAT Gateway?

## 🎯 Real-World Scenario & Context

During our OCI infrastructure setup, we securely accessed our **Private VM** using the **OCI Bastion Service** (via SSH Port Forwarding). Since the server resides in a **Private Subnet**, exposing it directly to the public internet using an **Internet Gateway (IGW)** would violate core cloud security principles.

However, once inside the Private VM, we encountered a practical challenge:
* We needed to set up a **Web Server (Nginx)** and perform **OS patch updates** (`yum install`).
* Since Private Subnets do not have a Public IP or Internet Gateway, outbound repository access was completely blocked (resulting in `100% packet loss`).

This is precisely where the **NAT Gateway (NGW)** comes into play.

---

## 💡 The Solution: NAT Gateway

To fulfill operational needs without compromising security:
1. **No Inbound Risk:** We do NOT assign a Public IP to the VM, keeping it fully hidden from external hackers/scanners.
2. **Controlled Outbound Access:** We route outbound traffic through a **NAT Gateway**, allowing the Private VM to download packages, patches, and dependencies safely.
3. **Unidirectional Security:** Traffic can only originate from **inside** the Private VM to the internet. The outside world can never initiate an incoming connection to our private server.

---

## 🎙️ Interview Explanation (How to Present This)

> *"In our deployment, we accessed our application server in a Private Subnet via OCI Bastion Service. When we tried to deploy an Nginx web server and update Linux packages, the operation timed out because private instances have no direct internet route.*
>
> *Adding an Internet Gateway was out of the question due to security compliance—we couldn't risk exposing private workloads to inbound threats. To solve this, we attached a **NAT Gateway** to our VCN and added a `0.0.0.0/0` route to the Private Subnet's Route Table.*
>
> *This provided unidirectional outbound internet access strictly for updates, patches, and package installations, while keeping the instance completely invisible to inbound public traffic."*

Now I am trying to install web server on private VM

first trying

~~~
ping -c 3 google.com
~~~
<img width="835" height="298" alt="image" src="https://github.com/user-attachments/assets/b61b7a1a-1cb4-476a-829a-55defb3f757f" />


~~~
yum install nginx -y
~~~

But its giving an error

<img width="971" height="227" alt="image" src="https://github.com/user-attachments/assets/090e8710-46ed-4670-a031-70b79e10ffd2" />



### ❌ Failure Explanation (Why `yum install` Failed)

**Error Observed:** 
The `yum install nginx -y` command timed out or got stuck indefinitely while trying to resolve and connect to the software repository base URLs.

**Root Cause Analysis:**
1. **Missing Outbound Route:** The Private Subnet's Route Table does not have a route to a **NAT Gateway (`0.0.0.0/0`)**.
2. **No Direct Internet Access:** Private instances intentionally lack Public IP addresses and Internet Gateways (IGW) for security reasons.
3. **Outbound Traffic Blocked:** Although SSH Inbound access (Port 22) is established via Bastion Tunnel, the VM cannot initiate outbound HTTP/HTTPS connections to download software packages.

> **Note:** Opening HTTP (Port 80) or HTTPS (Port 443) in the Security List's *Ingress Rules* only allows incoming web traffic to the server. It does **NOT** provide outbound internet capability required for package installation. Outbound repository connections require a **NAT Gateway** attached to the VCN's Private Route Table.

Now adding NAT Gateway in OCI Console

1. Open the OCI Console ➔ Navigate to Networking ➔ Virtual Cloud Networks (VCN).

2. In your VCN, click on Gateways and verify whether a NAT Gateway already exists.

   * If it does not exist, click Create NAT Gateway, provide a name, and create it.

<img width="1661" height="867" alt="image" src="https://github.com/user-attachments/assets/8aaeaf68-de21-4cdd-8a9f-89ab4071e88c" />

<img width="1917" height="830" alt="image" src="https://github.com/user-attachments/assets/9ac956a9-3454-442e-9af2-e8ee9834f936" />

<img width="1592" height="532" alt="image" src="https://github.com/user-attachments/assets/333dae77-ea6d-42c6-8094-be850e3697e1" />



3. Now navigate to your Private Subnet and open its associated Route Table.



4. Click Add Route Rules and enter the following details:

   * Target Type: NAT Gateway
   * Destination CIDR Block: 0.0.0.0/0
   * Target NAT Gateway: Select your NAT Gateway



5. Click Add Route Rules.

<img width="1911" height="832" alt="image" src="https://github.com/user-attachments/assets/f6372a01-d3a3-4014-8072-81bd7de8c0b6" />

<img width="1597" height="752" alt="image" src="https://github.com/user-attachments/assets/6dc5cfe1-94f8-4bb4-b379-0d50781e8d4d" />

Now install web server

<img width="822" height="361" alt="image" src="https://github.com/user-attachments/assets/b6366d3b-bf29-42c2-9795-8f721e380d2a" />

Now we can see it is successfully installed

<img width="1916" height="972" alt="image" src="https://github.com/user-attachments/assets/90ffb084-c78e-433d-8df6-7f898a515f0b" />

<img width="1917" height="433" alt="image" src="https://github.com/user-attachments/assets/d034443c-f0b3-4eaf-ad37-ac78b4f8885b" />

### Nginx Service Management Commands

~~~
systemctl start nginx
~~~

~~~
systemctl start nginx: Starts the Nginx web server service immediately.
~~~
~~~
systemctl enable nginx
~~~


systemctl enable nginx: Configures the Nginx service to start automatically whenever the server boots up.
~~~
systemctl status nginx
~~~
systemctl status nginx: Displays the current status of the Nginx service (e.g., active/running or stopped).




















