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

📸 Screenshot:
- Hub VCN
- Public Subnet
- Bastion Instance

---

## Step 2 - Create Spoke VCN

Created a separate Spoke VCN containing:

- Private App Subnet
- No Public IP

📸 Screenshot:
- Spoke VCN
- App Subnet

---

## Step 3 - Harden the Bastion Server

Installed required software on the Bastion Server.

### Apache Installation

```bash
sudo dnf install -y httpd
```

### Nginx Installation

```bash
sudo dnf install -y nginx
```

### Zip Installation

```bash
sudo dnf install -y zip
```

### Unzip Installation

```bash
sudo dnf install -y unzip
```

📸 Screenshot:
- Installed software on Bastion Server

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

## Step 5 - Create DRG

Created a Dynamic Routing Gateway.

Navigation:

```text
Networking
→ Dynamic Routing Gateways
→ Create DRG
```

📸 Screenshot:
- DRG Details

---

## Step 6 - Attach Hub VCN to DRG

Created DRG Attachment for Hub VCN.

📸 Screenshot:
- Hub VCN Attachment

---

## Step 7 - Attach Spoke VCN to DRG

Created DRG Attachment for Spoke VCN.

📸 Screenshot:
- Spoke VCN Attachment

---

## Step 8 - Configure Route Tables

### Hub VCN Route Table

Added route to Spoke CIDR through DRG.

Example:

```text
Destination: 10.0.1.0/24
Target Type: DRG
```

### Spoke VCN Route Table

Added route to Hub CIDR through DRG.

Example:

```text
Destination: 10.0.0.0/24
Target Type: DRG
```

📸 Screenshot:
- Hub Route Table
- Spoke Route Table

---

## Step 9 - Configure Security Rules

### Required Rules

#### Ingress

```text
Protocol: ICMP
Source: Hub CIDR
```

```text
Protocol: TCP
Port: 22
Source: Hub CIDR
```

#### Egress

```text
Protocol: TCP
Destination: Hub CIDR
```

```text
Protocol: ICMP
Destination: Hub CIDR
```

📸 Screenshot:
- Security List Rules

---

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

---

# Conclusion

Successfully implemented a Hub-and-Spoke architecture using OCI DRG Version 2. Established secure connectivity between Hub and Spoke VCNs, validated routing and security configurations, resolved connectivity issues using Network Path Analyzer, and verified successful software inheritance by creating a Custom Image from a hardened Bastion Server and deploying a private application server from that image.

This implementation demonstrates OCI networking, routing, DRG connectivity, custom image management, troubleshooting, and validation of software inheritance in a secure private environment.