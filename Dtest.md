# OCI Hub-and-Spoke Connectivity Using DRG and Custom Image Validation

## Objective

The objective of this lab was to establish secure connectivity between Hub and Spoke VCNs using a Dynamic Routing Gateway (DRG), validate communication between instances, and verify that software installed on a hardened source VM was successfully inherited by a new private instance created from a Custom Image.

---

# DRG vs LPG Overview

## What is LPG (Local Peering Gateway)?

Local Peering Gateway (LPG) was used to connect two VCNs within the same OCI region.

### Features

- Connects VCNs in the same region.
- Private communication between VCNs.
- No internet traffic involved.
- Simple VCN-to-VCN connectivity.

### Limitations

- Works only within the same region.
- Requires separate LPGs in each VCN.
- Not suitable for large-scale hub-and-spoke architectures.

### Architecture

```text
VCN-A  <-- LPG -->  VCN-B
```

---

## What is DRG (Dynamic Routing Gateway)?

Dynamic Routing Gateway (DRG) is a virtual router used to connect VCNs with other OCI networks.

DRG supports:

- Hub-and-Spoke Architecture
- Remote Peering
- Site-to-Site VPN
- FastConnect
- Cross-region connectivity

---

## DRG Version 1

### Features

- Supported Remote Peering Connections (RPC).
- Supported connectivity with on-premises networks.
- Limited routing capabilities.
- Less flexible route management.

### Limitations

- No advanced route distribution.
- No centralized routing design.
- Not ideal for complex architectures.

---

## DRG Version 2 (Current Recommended Version)

DRG Version 2 introduced advanced routing and route distribution capabilities.

### Features

- Supports same-region VCN connectivity.
- Supports cross-region VCN connectivity.
- Supports Hub-and-Spoke architecture.
- Multiple Route Tables.
- Route Distribution.
- Centralized network management.
- Better scalability.

### Benefits

Instead of using LPGs for same-region connectivity and RPCs for cross-region connectivity, a single DRG can now be used for both.

### Architecture

```text
                 DRG
                  |
    --------------------------------
    |              |              |
 Hub VCN       Spoke VCN-1    Spoke VCN-2
```

---

# Lab Architecture

## Hub VCN

### Components

- Public Subnet
- Bastion / Jump Server
- Public IP + Private IP
- Hardened Source Instance

---

## Spoke VCN

### Components

- Private App Subnet
- Application Server
- No Public IP
- Created using Custom Image

---

## High-Level Architecture

```text
                         Internet
                             |
                        Bastion VM
                       (Hub VCN)
                             |
                             |
                            DRG
                             |
                             |
                  -----------------------
                  |                     |
             Spoke VCN             App Subnet
                                       |
                               spoke-swiggy-vm-01
```

---

# Implementation Steps

## Step 1 - Create Hub VCN

Created a Hub VCN containing:

- Public Subnet
- Bastion Jump Server
- Internet Access


---

## Step 2 - Create Spoke VCN

Created a separate Spoke VCN containing:

- Private App Subnet
- No Public IP

---

## Step 3 - Harden the Bastion Server

Installed required software on the Bastion Server.

### Apache Installation

```bash
sudo dnf install -y httpd
```

### Zip Installation

```bash
sudo dnf install -y zip
```

### Unzip Installation

```bash
sudo dnf install -y unzip
```

---

## Step 4 - Create Custom Image

Created a custom image from the hardened Bastion Server.

Navigation:

```text
Compute
→ Bastion Server
→ More Actions
→ Create Custom Image
```

Image Name:

```text
bastion-jump-server-image
```

📸 Screenshot:
- Custom Image Creation

---

<img width="1595" height="510" alt="image" src="https://github.com/user-attachments/assets/504ada01-1de4-43e8-b7e1-9f47a5eba4d6" />

# Network Design

## Hub VCN

| Component | CIDR |
|------------|------------|
| Hub VCN | `10.0.0.0/24` |
| Public Subnet | `10.0.0.0/25` |
| Private Subnet | `10.0.0.128/25` |

### Hub VCN Resources

| Resource | Purpose |
|-----------|----------|
| Bastion Jump Server | Administrative Access |
| DRG Attachment | Connectivity to Spoke VCN |

---

## Dev Spoke VCN

| Component | CIDR |
|------------|------------|
| Dev Spoke VCN | `10.0.1.0/24` |
| App Subnet | `10.0.1.0/26` |
| Future Subnet 1 | `10.0.1.64/27` |
| Future Subnet 2 | `10.0.1.96/27` |

### Spoke VCN Resources

| Resource | Purpose |
|-----------|----------|
| App Server (spoke-swiggy-vm-01) | Private Application Server |
| DRG Attachment | Connectivity to Hub VCN |

---

## Hub-and-Spoke Architecture

```text
Hub VCN (10.0.0.0/24)
│
├── Public Subnet (10.0.0.0/25)
│      └── Bastion Jump Server
│
└── Private Subnet (10.0.0.128/25)

                │
                │
               DRG
                │
                │

Dev Spoke VCN (10.0.1.0/24)
│
├── App Subnet (10.0.1.0/26)
│      └── spoke-swiggy-vm-01
│
├── Future Subnet 1 (10.0.1.64/27)
│
└── Future Subnet 2 (10.0.1.96/27)
```

---

## Routing Configuration

### Hub VCN Public Subnet Route Table

| Destination CIDR | Target |
|------------------|---------|
| `10.0.1.0/26` | DRG |

### Spoke dev app subnet Route Table

| Destination CIDR | Target |
|------------------|---------|
| `10.0.0.0/25` | DRG |

---

## Security Rules

### Hub public subnet security list

Allow communication to Spoke VCN:


| Direction | Protocol | CIDR |
|-----------|----------|------|
| Ingress | TCP 22 (SSH) | `122.168.64.153/32` |
| Egress | ICMP | `10.0.1.0/26` |
| Egress | TCP 22 (SSH) | `10.0.1.0/26` |

**Note:** SSH access to the Bastion Server is restricted to a specific public IP (`193.122.143.52/32`) instead of allowing access from the entire internet (`0.0.0.0/0`).


### Security list of swiggy-dev-app-subnet

Allow communication from Hub VCN:

| Direction | Protocol | CIDR |
|------------|----------|---------|
| Ingress | ICMP | `10.0.0.0/25` |
| Ingress | TCP 22 | `10.0.0.0/25` |
| Egress | All Protocol | `0.0.0.0/0` |

---

Step 1: Create DRG Networking → Dynamic Routing Gateways→ Create DRG

<img width="1915" height="766" alt="image" src="https://github.com/user-attachments/assets/e68ece45-3f6c-4508-9df7-810b0174825c" />

<img width="1620" height="452" alt="image" src="https://github.com/user-attachments/assets/4cd674ef-feea-4657-8754-5dd54210cf03" />

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/662126ea-608c-45cc-9948-f02c75ff5ebb" />

<img width="1627" height="547" alt="image" src="https://github.com/user-attachments/assets/c4f7ef54-a502-4713-911d-676e4db0d8b1" />



Step 2: Attach Hub VCN to DRG

<img width="1921" height="736" alt="image" src="https://github.com/user-attachments/assets/db0b0b67-79e4-4fb4-981d-91364637d394" />

select the DRG that you have created by selecting the right compartment

<img width="1915" height="747" alt="image" src="https://github.com/user-attachments/assets/522f81b5-3bf0-4600-8a0a-f5cff7108e88" />

<img width="1627" height="721" alt="image" src="https://github.com/user-attachments/assets/46a83f5c-7126-4718-a43e-9841c32ca289" />

Step 3: Attach Spoke VCN to DRG

<img width="1917" height="735" alt="image" src="https://github.com/user-attachments/assets/b37f3a67-d5cd-4e59-9e7d-5cb2784922a2" />

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/0b23a21a-a930-42b2-a5b7-8039c87dfe3b" />


<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/9199ae58-db31-461b-81be-9941844b225c" />

<img width="1626" height="624" alt="image" src="https://github.com/user-attachments/assets/35b177b6-7a9d-42a0-bc06-bc68adf116fc" />

Now if we go to Networking-> Customer connectivity->DRG-> select my DRG i.e Hub-Spoke-DRG-> Attachements

if we select the hub-network-compartment we can see the hub-vcn-attachment

<img width="1919" height="712" alt="image" src="https://github.com/user-attachments/assets/d1bda3d5-b022-435e-990f-e542cc1ee55e" />

if we select swiggy-dev-network-compartment we can see the spoke-swiggy-vcn-attachment

<img width="1622" height="631" alt="image" src="https://github.com/user-attachments/assets/23ce543d-faee-4ca1-b4dd-102ab0bf45fb" />

now we can say that the DRG has two VCN attachments: one attached to the Hub VCN and another attached to the Spoke VCN."

### In the OCI Network Visualizer, by selecting the root compartment and all child compartments, we can view the DRG and all its VCN attachments, providing a complete picture of the hub-and-spoke network topology.

<img width="1521" height="791" alt="image" src="https://github.com/user-attachments/assets/33ed1c13-43eb-4a42-913d-92c480d9c7a2" />



## Phase 2: Route Table Configuration

### Step 6: Hub App Subnet Route Table

click on hub-public-subnet

<img width="1922" height="722" alt="image" src="https://github.com/user-attachments/assets/0171aa35-79e0-4d6b-a659-13a4bf269417" />

click on hub-route-table

<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/f595dcf0-5523-4e48-a8b5-a13015a05ad1" />

<img width="1917" height="657" alt="image" src="https://github.com/user-attachments/assets/aee6c285-295e-4340-84b7-a9d17b14d592" />

select DRG and in destination CIDR block give the CIDR of spoke app-subnet(select the CIDR of spoke app subnet from the network visualizer)

<img width="1917" height="791" alt="image" src="https://github.com/user-attachments/assets/2f0083a2-0a03-4b5c-b928-5227bb6b3ec7" />

<img width="1917" height="770" alt="image" src="https://github.com/user-attachments/assets/8317b7fa-143a-4088-9cf2-41ce7cc6bf1e" />

<img width="1592" height="757" alt="image" src="https://github.com/user-attachments/assets/cc721bab-f75b-40f0-9a3d-ce6cf7385f13" />

### Step 7: Spoke App Subnet Route Table

<img width="1919" height="820" alt="image" src="https://github.com/user-attachments/assets/2a67c3fa-fab7-420f-bf96-b967f5b59d5d" />

<img width="1917" height="671" alt="image" src="https://github.com/user-attachments/assets/5c98f016-599f-4b18-ab66-4af60a37cb20" />

select DRG and in destination CIDR block give the CIDR of hub-public-subnet(select the CIDR of hub-public-subnet from the network visualizer)

<img width="1917" height="731" alt="image" src="https://github.com/user-attachments/assets/881aa5cd-0cdc-4747-b4a2-4791af3472f1" />

<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/f203bb88-57e8-4ef6-a01c-a658d77468ac" />

<img width="1621" height="585" alt="image" src="https://github.com/user-attachments/assets/bd1c31c3-86e8-45f5-9f56-ec55b96a2fb3" />

## Phase 3: Security Rules

###  Step 8: Hub Security Rules

Hub App Subnet Security List or in  NSG :
egress rule in hub public subnet security rule give the CIDR of app-subnet for ICMP


<img width="1637" height="365" alt="image" src="https://github.com/user-attachments/assets/9dc69bca-20e6-4a0b-ae4e-dfde4fe96bc3" />

now ingress rule in app subnet security list give the CIDR of hub public subnet

<img width="1652" height="606" alt="image" src="https://github.com/user-attachments/assets/271b8f89-e925-45c7-9d34-dbcbd3f3e416" />

ping is working fine

<img width="1595" height="717" alt="image" src="https://github.com/user-attachments/assets/5449c9ba-2679-4942-b645-79cb99705ddc" />

<img width="802" height="429" alt="image" src="https://github.com/user-attachments/assets/bf66eb3b-9ecf-442f-a3ad-c2a17f662e0e" />

<img width="1027" height="66" alt="image" src="https://github.com/user-attachments/assets/08422b1c-cdbb-488e-b557-3a837ca6396d" />

<img width="1916" height="766" alt="image" src="https://github.com/user-attachments/assets/825b9eab-6112-4a2a-a7a6-3cddf62e9467" />

The Network Path Analyzer reported **"Ingress access control: Security not applicable"** because the traffic was already blocked at the source (Hub) egress security rules and never reached the destination security evaluation stage.


<img width="1697" height="755" alt="image" src="https://github.com/user-attachments/assets/cc4e24e2-988d-4734-88a5-55e8fd1b586a" />



<img width="867" height="145" alt="image" src="https://github.com/user-attachments/assets/d84082fa-23e3-47ad-9408-4fa5a042f023" />

<img width="997" height="40" alt="image" src="https://github.com/user-attachments/assets/24e58825-cda8-4880-934b-7e8644f2f993" />

getting the below error

<img width="917" height="157" alt="image" src="https://github.com/user-attachments/assets/9753d029-09dc-4053-98db-b01ff1a36aa0" />

change the permission and it worked and I successfully logged in to spoke vm

~~~
chmod 600 newprivatekey.pem
~~~


<img width="932" height="130" alt="image" src="https://github.com/user-attachments/assets/47ac9df4-c6ef-4d57-9485-ef52f350e2c1" />

Telnet is also working

<img width="614" height="148" alt="image" src="https://github.com/user-attachments/assets/65aec6de-be6a-4cde-aa10-9be7c0e31d5a" />

Reverse Ping Validation from Spoke VM to Hub VM

<img width="805" height="76" alt="image" src="https://github.com/user-attachments/assets/9f339f3f-86fc-4bfb-85d5-6a1937590061" />

Reverse ICMP connectivity from the Spoke VM to the Hub VM is not working and requires further troubleshooting.

now we have to check the incoming (Ingress) security list of hub public subnet

adding the private app subnet CIDR and protocol ICMP

<img width="1577" height="542" alt="image" src="https://github.com/user-attachments/assets/bb327688-64e9-4dbd-906e-5557a49ded32" />

now ping is working fine

<img width="1611" height="777" alt="image" src="https://github.com/user-attachments/assets/19d2c837-3aba-43ae-8ae4-28f98054d045" />

## Reverse Connectivity Validation

To validate bidirectional communication, ICMP connectivity was also tested from the Spoke VM to the Hub Bastion Server.

```bash
ping 10.0.0.54
```

Result:

```text
31 packets transmitted, 31 received, 0% packet loss
```

**Validation Successful**

This confirmed that routing and security rules were correctly configured in both directions between the Hub and Spoke VCNs.

### Validating Software and Hardening Inheritance on the Spoke VM Created from the Custom Image

~~~
unzip -v
~~~

<img width="1306" height="677" alt="image" src="https://github.com/user-attachments/assets/d038675e-03ce-4898-bb2d-cd9fcbd17d94" />

~~~
zip -v
~~~

<img width="1465" height="725" alt="image" src="https://github.com/user-attachments/assets/9a9dfcce-7e6b-491b-a799-f9e9ff443ba0" />


~~~
sudo systemctl status httpd
~~~

<img width="1640" height="434" alt="image" src="https://github.com/user-attachments/assets/4eed1aed-f812-40b1-b207-ee78ce2886f5" />


The validation confirms that all required software packages were successfully inherited from the source custom image to the Spoke VM.

# Troubleshooting Performed

## Issue 1 - SSH Connection Hanging

While attempting SSH connectivity from the Bastion Server to the private Spoke VM, the session continuously hung and never established a connection.

### Investigation

Used OCI Network Path Analyzer to trace the network path.

Navigation:

```text
Networking
→ Network Path Analyzer
```

### Root Cause

Missing TCP egress rule in the Security List.

### Resolution

Added the required TCP egress rule and re-tested connectivity.

📸 Screenshot:
- Network Path Analyzer Result
- Security List Update

---

## Issue 2 - SSH Key Authentication Failure

After fixing the routing and security issue, SSH still failed.

Error:

```text
Permission denied (publickey)
```

### Root Cause

Incorrect private key was being used.

### Resolution

Created a new PEM file and copied the correct private key content.

```bash
mkdir keys
cd keys
vi newprivatekey.pem
chmod 600 newprivatekey.pem
```

Successfully connected using:

```bash
ssh -i newprivatekey.pem opc@10.0.1.30
```

📸 Screenshot:
- Successful SSH Login

---

# Connectivity Validation

## ICMP Validation

From Bastion Server:

```bash
ping 10.0.1.30
```

Result:

```text
0% Packet Loss
```

✅ Successful

---

## SSH Validation

```bash
ssh -i newprivatekey.pem opc@10.0.1.30
```

Result:

```text
[opc@spoke-swiggy-vm-01 ~]$
```

✅ Successful

---

# Custom Image Validation

A new private instance was launched using the custom image created from the hardened Bastion Server.

Instance Name:

```text
spoke-swiggy-vm-01
```

---

## Apache Validation

```bash
rpm -qa | grep httpd
```

Result:

```text
httpd
httpd-core
httpd-tools
httpd-filesystem
```

✅ Successful

---

## ZIP Validation

```bash
zip -v
```

✅ Successful

---

## UNZIP Validation

```bash
unzip -v
```

✅ Successful

---

## Combined Validation

```bash
rpm -qa | egrep 'httpd|zip|unzip'
```

Result:

```text
httpd packages found
zip package found
unzip package found
```

✅ Software successfully inherited from Custom Image

---

# Validation Summary

| Validation Item | Status |
|---------------|---------|
| DRG Created | ✅ |
| Hub VCN Attached | ✅ |
| Spoke VCN Attached | ✅ |
| Route Tables Configured | ✅ |
| Security Lists Configured | ✅ |
| ICMP Connectivity | ✅ |
| SSH Connectivity | ✅ |
| Custom Image Created | ✅ |
| Spoke VM Created | ✅ |
| Apache Validation | ✅ |
| Zip Validation | ✅ |
| Unzip Validation | ✅ |
| Software Inheritance Verified | ✅ |

Bidirectional connectivity between the Hub and Spoke VCNs was successfully established and validated using ICMP (Ping), TCP (Telnet), and SSH connectivity tests through the DRG." 🚀

✅ Spoke VM → Hub VM ICMP Working
✅ Hub VM → Spoke VM ICMP Working
✅ DRG Routing Working in Both Directions
✅ Security Lists Correctly Configured
✅ Bidirectional Connectivity Verified


---

# Conclusion

Successfully implemented a Hub-and-Spoke architecture using OCI DRG Version 2. Established secure connectivity between Hub and Spoke VCNs, validated routing and security configurations, resolved connectivity issues using Network Path Analyzer, and verified successful software inheritance by creating a Custom Image from a hardened Bastion Server and deploying a private application server from that image.

This implementation demonstrates OCI networking, routing, DRG connectivity, custom image management, troubleshooting, and validation of software inheritance in a secure private environment.









