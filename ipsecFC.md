# OCI DRG Attachments: VCN Attachment, IPSec VPN, and FastConnect

## Overview

A **Dynamic Routing Gateway (DRG)** is a virtual router in Oracle Cloud Infrastructure (OCI) that provides connectivity between a VCN and external networks.

A DRG can support multiple types of attachments:

- VCN Attachment
- IPSec VPN Attachment
- FastConnect Attachment

These attachments enable communication between OCI resources and on-premises environments.

---

# 1. VCN Attachment

A VCN Attachment connects a Virtual Cloud Network (VCN) to a DRG.

### Use Cases

- Hub-and-Spoke Architecture
- Remote Peering
- Connectivity to On-Premises Networks through VPN or FastConnect

### Architecture

```text
VCN
 |
 |
DRG
```

---

# 2. IPSec VPN (Site-to-Site VPN)

## What is IPSec VPN?

IPSec VPN is a secure Site-to-Site connectivity solution that connects an On-Premises Network to OCI using encrypted tunnels over the public internet.

Although the traffic travels through the internet, all data is encrypted before transmission.

This is commonly referred to as:

**Encryption in Transit**

---

## IPSec VPN Architecture

```text
On-Premises Network
        |
   VPN Device
        |
     Internet
        |
 IPSec Encrypted Tunnel
        |
   OCI VPN Gateway
        |
       DRG
        |
       VCN
```

---

## How IPSec VPN Works

1. Traffic leaves the On-Premises Network.
2. Data is encrypted using IPSec protocols.
3. The encrypted traffic travels across the public internet.
4. OCI VPN Gateway receives and decrypts the traffic.
5. Traffic is routed through the DRG to the target VCN.

---

## Security Features

- IPSec Encryption
- AES Encryption Algorithms
- SHA Authentication
- IKEv1 / IKEv2 Support
- Secure Tunnel Communication

---

## Advantages of IPSec VPN

✅ Cost Effective

✅ Quick Deployment

✅ Secure Connectivity

✅ No Dedicated Circuit Required

---

## Limitations of IPSec VPN

❌ Internet Dependent

❌ Variable Latency

❌ Limited Bandwidth

❌ Performance Can Be Affected by Internet Congestion

---

# Customer Premises Equipment (CPE)

## What is CPE?

CPE (Customer Premises Equipment) represents the VPN device located in the customer's data center or office network.

### Examples

- Cisco ASA
- Palo Alto Firewall
- FortiGate Firewall
- Juniper SRX

OCI requires information about the remote VPN device before establishing a Site-to-Site VPN connection.

---

# Information Required from the Network Team

Before creating a VPN connection, gather the following information:

## 1. Public IP Address of VPN Device

Example:

```text
203.0.113.10
```

---

## 2. On-Premises Network CIDR

Example:

```text
192.168.10.0/24
```

---

## 3. VPN Device Vendor

Example:

- Cisco
- Palo Alto
- FortiGate
- Juniper

---

## 4. BGP ASN (If Using Dynamic Routing)

Example:

```text
65001
```

---

# OCI Site-to-Site VPN Configuration Steps

## Step 1: Create a DRG

```text
Networking
 → Dynamic Routing Gateways
 → Create DRG
```

---

## Step 2: Attach DRG to VCN

```text
DRG
 → Create Attachment
 → VCN Attachment
```

---

## Step 3: Create CPE

Navigate to:

```text
Networking
 → Customer Premises Equipment
 → Create CPE
```

Provide:

- Name
- Public IP Address of VPN Device

Example:

```text
203.0.113.10
```

---

## Step 4: Create IPSec Connection

```text
Networking
 → Site-to-Site VPN
 → Create IPSec Connection
```

Select:

- DRG
- CPE

---

## Step 5: OCI Creates Two VPN Tunnels

OCI automatically creates:

```text
Tunnel 1
Tunnel 2
```

This provides redundancy and high availability.

---

## Step 6: Download VPN Configuration

Open the IPSec Connection and select:

```text
Download Configuration
```

Choose your VPN vendor:

- Cisco
- Palo Alto
- FortiGate
- Juniper

OCI generates a vendor-specific configuration file.

---

# What Does the Downloaded Configuration Contain?

## OCI Tunnel Public IP Addresses

Example:

```text
129.x.x.x
140.x.x.x
```

---

## Pre-Shared Key (PSK)

Example:

```text
X8hj@34dfY78
```

This secret key is used to authenticate both VPN endpoints.

---

## IKE Version

Example:

```text
IKEv2
```

---

## Encryption Parameters

Example:

```text
AES256
SHA256
DH Group
```

---

# Responsibilities of the Network Team

The Network Team configures the VPN device by:

1. Creating VPN Tunnels
2. Configuring OCI Tunnel Public IPs
3. Configuring the Pre-Shared Key (PSK)
4. Configuring IKE Policies
5. Configuring Routing

---

# When Does the VPN Tunnel Become UP?

The tunnel status changes to **UP** when:

- PSK Matches on Both Sides
- Encryption Parameters Match
- Routing Is Correct
- Firewall Rules Allow VPN Traffic

Example:

```text
Tunnel Status = UP
```

---

# Common Reasons for Tunnel Down Status

- Incorrect PSK
- Incorrect Public IP
- Firewall Blocking VPN Traffic
- IKE Version Mismatch
- Missing Routes
- Missing Security Rules

---

# IPSec VPN Traffic Flow

```text
192.168.10.10
      |
      |
 IPSec Tunnel
      |
      |
10.0.0.10
```

Traffic remains encrypted while traveling through the internet.

---

# 3. FastConnect

## What is FastConnect?

FastConnect is a dedicated private network connection between an On-Premises Data Center and OCI.

Unlike IPSec VPN, FastConnect does not rely on the public internet.

---

## FastConnect Architecture

```text
On-Premises Data Center
          |
 Dedicated Fiber Circuit
          |
 FastConnect Provider
          |
 OCI FastConnect
          |
 DRG
          |
 VCN
```

---

# FastConnect Benefits

- Private Connectivity
- Low Latency
- High Bandwidth
- Consistent Performance
- Enterprise-Grade Reliability

---

# Common Bandwidth Options

- 1 Gbps
- 10 Gbps
- 100 Gbps

(Depending on the Service Provider)

---

# IPSec VPN vs FastConnect

| Feature | IPSec VPN | FastConnect |
|----------|-----------|-------------|
| Connectivity Type | Public Internet | Dedicated Private Circuit |
| Encryption | Yes | Optional |
| Cost | Low | High |
| Latency | Higher | Lower |
| Bandwidth | Limited | High |
| Reliability | Internet Dependent | Enterprise Grade |
| Setup Time | Minutes | Days or Weeks |

---

# Real-World Enterprise Architecture

Many organizations use:

- FastConnect as Primary Connectivity
- IPSec VPN as Backup Connectivity

```text
On-Premises Data Center
           |
      FastConnect
        (Primary)
           |
          DRG
           |
          VCN

           +
           |

      IPSec VPN
       (Backup)
```

This provides both performance and redundancy.

---

# FastConnect Configuration Steps

## Step 1: Create DRG

```text
Networking
 → Dynamic Routing Gateways
 → Create DRG
```

---

## Step 2: Attach DRG to VCN

```text
DRG
 → Create Attachment
 → VCN Attachment
```

---

## Step 3: Create FastConnect Virtual Circuit

```text
Networking
 → FastConnect
 → Create Virtual Circuit
```

---

## Step 4: Choose Circuit Type

Options:

- Private Virtual Circuit
- Public Virtual Circuit

Most enterprise deployments use:

```text
Private Virtual Circuit
```

---

## Step 5: Select FastConnect Provider

Examples:

- Tata Communications
- Airtel
- Equinix
- Megaport

---

## Step 6: Configure BGP Parameters

Provide:

```text
Customer ASN
Oracle ASN
```

BGP is used to exchange routes dynamically between OCI and the On-Premises Network.

---

## Step 7: Provider Activates Circuit

The connectivity provider provisions and activates the dedicated circuit.

---

## Step 8: Verify BGP Status

Expected State:

```text
BGP Status = UP
```

Once BGP is established, route exchange begins automatically.

---

# Interview Summary

## IPSec VPN

> IPSec VPN is a secure Site-to-Site connectivity solution that uses encrypted tunnels over the public internet to connect on-premises networks with OCI through a DRG.

---

## FastConnect

> FastConnect provides dedicated private connectivity between on-premises infrastructure and OCI, offering lower latency, higher bandwidth, and more predictable network performance than IPSec VPN.

---

# Quick Revision Notes

## IPSec VPN

- Secure over Public Internet
- Encrypted Tunnel
- Lower Cost
- Faster Deployment
- Suitable for Small and Medium Environments

## FastConnect

- Dedicated Private Connectivity
- Low Latency
- High Bandwidth
- Higher Cost
- Preferred for Enterprise Workloads

## DRG

- Central OCI Virtual Router
- Connects VCNs, IPSec VPNs, and FastConnect Circuits
- Enables Hybrid Cloud Connectivity

---

# Easy Interview One-Liner

**VPN = Secure over Internet**

**FastConnect = Dedicated Private Connection**

**DRG = OCI Router Connecting VCNs, VPNs, and FastConnect**