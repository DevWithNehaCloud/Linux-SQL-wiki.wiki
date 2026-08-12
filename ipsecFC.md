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



STEPS

1. first check that DRG is created and hub-vcn is already attached, checked the status and it was attached

2. create CPE

(In Production, the Public IP of the On-Prem Firewall/VPN Device goes here.)

So OCI will assume that:

1.1.1.1

has a Cisco/Fortigate/Palo Alto VPN Device sitting behind it.

However, since there won't actually be any VPN Device configured there, later on:

Tunnel 1 = DOWN

Tunnel 2 = DOWN

will be displayed.

This is the expected behavior.

<img width="1917" height="766" alt="image" src="https://github.com/user-attachments/assets/857a1c5b-44cb-466a-88c0-765ef110e9db" />

its created

<img width="1919" height="802" alt="image" src="https://github.com/user-attachments/assets/86a60c49-2f1f-4b72-a26d-5061f86b2de2" />

3. After creating the CPE,
we will go to:

Networking
→ Site-to-Site VPN
→ Create IPSec Connection

There, we will select:

DRG = your existing Hub DRG

CPE = Lab-CPE

OCI will then:

✅ Create Tunnel 1

✅ Create Tunnel 2

✅ Generate PSK

✅ Provide Oracle VPN IPs

✅ Provide Configuration Download option

Now OCI is assuming that:

Palo Alto Firewall
Public IP = 1.1.1.1

is present on the On-Premises side.

The next step is to Create IPSec Connection.

### Step 3: Create IPSec Connection

Go to the Console:

Networking

→ Site-to-Site VPN

→ Create IPSec Connection

IPSec Connection Name:

Lab-IPSec-VPN

Customer-Premises Equipment:

Select: Lab-CPE

Dynamic Routing Gateway:

Select: Hub-DRG

(Which is already attached to the Hub VCN)

Static Route CIDRs:

This is a very important field.

Here, OCI is asking: Which is the On-Premises Network?

For the lab, enter:

192.168.10.0/24

or

172.16.0.0/16

What does this mean?

OCI will understand that the 192.168.10.0/24 network exists on the other side of the VPN tunnel.

In Production, this is the actual Data Center CIDR.

<img width="1926" height="628" alt="image" src="https://github.com/user-attachments/assets/ca203902-e969-43ef-a390-b813587de955" />

<img width="1901" height="667" alt="image" src="https://github.com/user-attachments/assets/e492897c-59c8-443a-9fb6-68bf79136fa0" />

<img width="1491" height="632" alt="image" src="https://github.com/user-attachments/assets/62a6f8e2-efb4-4a7e-ad8a-11d693101120" />

<img width="1580" height="517" alt="image" src="https://github.com/user-attachments/assets/a29b8c50-e1d0-4bbd-a2f8-31b584a6d186" />

<img width="1912" height="706" alt="image" src="https://github.com/user-attachments/assets/f43c01d6-6a25-4097-afc5-b67090ae1649" />

throw error because in both the tunnel give ip

<img width="1107" height="267" alt="image" src="https://github.com/user-attachments/assets/1018bb9c-ba1b-403c-9b79-4cb5abf2463c" />

<img width="1692" height="257" alt="image" src="https://github.com/user-attachments/assets/2882d6a0-48d2-4f8d-acd0-3074466dba55" />

And yes, the ASN will remain the same (65001) for both tunnels; only the tunnel interface IPs will be different.

again it was giving API error so changed the IPs for tunnel1 and tunnel2

Tunnel 1
BGP ASN
65001

IPv4 inside tunnel interface - CPE
10.10.10.1/30

IPv4 inside tunnel interface - Oracle
10.10.10.2/30
Tunnel 2
BGP ASN
65001

IPv4 inside tunnel interface - CPE
10.10.20.1/30

IPv4 inside tunnel interface - Oracle
10.10.20.2/30

<img width="1597" height="757" alt="image" src="https://github.com/user-attachments/assets/bd6deb0f-53d3-4f16-bd03-5b08f01914a3" />
Now, why is the Tunnel DOWN?

Because the OCI side is configured, but nothing is configured on the other side (CPE).

Right now, OCI thinks:

CPE Public IP = 1.1.1.1

However:

1.1.1.1

is Cloudflare DNS, not a Palo Alto Firewall! 😄

Therefore:

Plaintext
OCI
 |
 |-----> 1.1.1.1
 |
No VPN Response
So the Tunnel will remain DOWN.

What have we done so far?
Step 1: DRG Created

Step 2: DRG Attached to Hub VCN

Step 3: CPE Created (Public IP = 1.1.1.1)

Step 4: IPSec Connection Created

Step 5: Tunnel 1 & Tunnel 2 Created

Step 6: BGP Dynamic Routing Enabled (ASN = 65001)

Now, the most Important Step
Now we need to see what OCI has generated for you.

Click on Tunnel 1.

<img width="1680" height="816" alt="image" src="https://github.com/user-attachments/assets/5a8d2247-e3f3-44b0-bbb5-168f49e04bfb" />


Download Configuration

Inside the tunnel or on the IPSec Connection page, you will find the Download Configuration button.

This is the exact file that is sent to the Network Team in Production.

That file will contain:

Oracle VPN Public IP

Pre-Shared Key (PSK)

BGP ASN

Oracle BGP Peer

Customer BGP Peer

Encryption Settings

IKE Version

Real Production Flow
In Production, the OCI Team provides this file to the Network Team:

Plaintext
Network Team
     ↓
Cisco / Palo Alto / Fortigate
     ↓
Configure VPN
     ↓
Tunnel UP
After that, OCI will display:

Tunnel 1 = UP

IPv4 BGP = UP

Interview Question
Why does OCI create two VPN tunnels?

Answer:

OCI automatically creates two IPSec tunnels to provide high availability and redundancy. If one tunnel fails, traffic can continue through the second tunnel without interrupting connectivity.


7. Frequently Asked Interview Questions
Q: Why does OCI automatically create two VPN tunnels for a single IPSec connection?
Answer: OCI creates dual IPSec tunnels to ensure High Availability (HA) and infrastructure redundancy. The tunnels are routed through separate physical paths within Oracle's network. If one tunnel fails due to maintenance, path degradation, or failure, traffic dynamically fails over to the second tunnel without session interruption.

# OCI Site-to-Site VPN (IPSec VPN) - Tunnel Configuration Details

## Tunnel Overview

After creating the IPSec VPN connection in OCI, the tunnel details provide all the information required by the Network Team to configure the on-premises VPN device (Cisco, Palo Alto, FortiGate, Juniper, etc.).

---

# 1. Oracle ASN and Customer ASN

### Tunnel Configuration

```text
Oracle BGP ASN   : 31898
Customer BGP ASN : 65001
```

### What Does This Mean?

In BGP (Border Gateway Protocol), routers identify themselves using an Autonomous System Number (ASN).

```text
OCI Router (DRG)
ASN = 31898

      ↕ BGP Session ↕

Customer Router (Palo Alto)
ASN = 65001
```

When the IPSec tunnel becomes operational, these two devices establish a BGP neighbor relationship and exchange routing information dynamically.

### Interview Answer

> Oracle ASN and Customer ASN are used to establish a BGP peering relationship between OCI DRG and the on-premises router. Once the IPSec tunnel is established, BGP dynamically exchanges routes between OCI and the on-premises environment.

---

# 2. Inside Tunnel Interface IP Addresses

### Tunnel Configuration

```text
CPE IP    : 10.10.10.1/30
Oracle IP : 10.10.10.2/30
```

### What Are These IP Addresses?

These are **not Public IP addresses**.

They are logical IP addresses assigned to both ends of the VPN tunnel and are used to establish the BGP session.

```text
Palo Alto Router
10.10.10.1
      |
 IPSec Tunnel
      |
10.10.10.2
OCI DRG
```

### Purpose

- Establish BGP Neighbor Relationship
- Exchange Routing Information
- Monitor Tunnel Connectivity

### Interview Answer

> Inside Tunnel Interface IPs are logical point-to-point IP addresses assigned to the VPN tunnel endpoints. They are primarily used for BGP peering and route exchange between OCI and the customer network.

---

# 3. Shared Secret (PSK)

### Tunnel Configuration

```text
Shared Secret : ********
```

### What Is a PSK?

PSK stands for **Pre-Shared Key**.

Example:

```text
MyVPN@12345
```

The same PSK must be configured on both:

- OCI VPN Tunnel
- Customer VPN Device

### Authentication Process

```text
OCI VPN
     |
     |  PSK Validation
     |
Customer Firewall
```

If the PSK does not match:

```text
OCI PSK ≠ Firewall PSK
```

Then:

```text
Tunnel Status = DOWN
```

### Interview Answer

> A Pre-Shared Key (PSK) is used to authenticate both VPN endpoints during tunnel establishment. The PSK must match on both OCI and the customer VPN device for the IPSec tunnel to come up successfully.

---

# 4. IKE Version

### Tunnel Configuration

```text
IKE Version = IKEv2
```

### What Is IKE?

IKE stands for:

```text
Internet Key Exchange
```

IKE is responsible for:

- Negotiating Security Parameters
- Authenticating VPN Peers
- Establishing IPSec Security Associations

### Current Industry Standard

```text
IKEv2
```

is the preferred version in modern enterprise environments.

### Interview Answer

> IKEv2 is used to negotiate and establish secure IPSec tunnels between OCI and the customer VPN device. It provides better security, performance, and reliability compared to IKEv1.

---

# 5. Oracle Can Initiate

### Tunnel Configuration

```text
INITIATOR_OR_RESPONDER
```

### Meaning

OCI can operate as:

- VPN Initiator
- VPN Responder

```text
OCI
 ↔
Customer VPN Device
```

### Benefits

- Flexible Tunnel Establishment
- Faster Tunnel Recovery
- Improved Connectivity Reliability

### Interview Answer

> INITIATOR_OR_RESPONDER means OCI can either initiate the VPN tunnel or respond to tunnel establishment requests from the customer VPN device.

---

# 6. NAT-T Enabled

### Tunnel Configuration

```text
NAT-T = AUTO
```

### What Is NAT-T?

NAT-T stands for:

```text
NAT Traversal
```

When a VPN device is located behind a NAT device, IPSec packets may not pass correctly.

To solve this issue, IPSec traffic is encapsulated using:

```text
UDP Port 4500
```

### Example

```text
Customer VPN Device
        |
      NAT
        |
      Internet
        |
       OCI
```

### Recommended Setting

```text
AUTO
```

is commonly used in production environments.

### Interview Answer

> NAT-T allows IPSec traffic to traverse Network Address Translation devices by encapsulating IPSec packets inside UDP port 4500.

---

# 7. Why Is the Tunnel Status DOWN?

### Current Lab Configuration

```text
Customer Public IP = 1.1.1.1
```

However:

```text
1.1.1.1
```

is actually Cloudflare's public DNS service and not a VPN device.

Since there is no actual Palo Alto firewall configured at that IP address:

```text
OCI
   |
   |-----> 1.1.1.1
   |
 No VPN Response
```

The tunnel cannot establish.

### Current Tunnel Status

```text
IPSec Status = DOWN
IPv4 BGP Status = DOWN
```

This behavior is completely expected in a lab environment.

### Interview Answer

> The IPSec tunnel remains DOWN because the configured CPE public IP does not correspond to an actual VPN device configured with matching tunnel parameters.

---

# Real Production Workflow

Once OCI generates the tunnel information, the OCI team shares the following details with the Network Team:

```text
Oracle VPN Public IP
Oracle ASN
Customer ASN
Pre-Shared Key (PSK)
IKE Version
Tunnel Interface IP Addresses
Encryption Parameters
```

The Network Team then configures the VPN device:

- Palo Alto
- Cisco ASA
- FortiGate
- Juniper SRX

### Tunnel Establishment Process

```text
Phase 1 Negotiation
        ↓
Phase 2 Negotiation
        ↓
IPSec Tunnel UP
        ↓
BGP Session UP
        ↓
Route Exchange Starts
```

### Final Tunnel Status

```text
Phase 1 = UP
Phase 2 = UP
IPSec   = UP
BGP     = UP
```

---

# Information Generated by OCI

OCI automatically generated the following tunnel parameters:

```text
Oracle ASN      = 31898
Customer ASN    = 65001

Tunnel Interface IPs
10.10.10.1
10.10.10.2

Shared Secret (PSK)

IKEv2

Oracle VPN Public IP
(129.x.x.x)
```

These are the exact details typically provided to the Network Team for configuring the customer VPN device.

---

# Quick Revision Notes

## Oracle ASN

```text
31898
```

Oracle's BGP Autonomous System Number.

---

## Customer ASN

```text
65001
```

Customer Router's BGP Autonomous System Number.

---

## Tunnel Interface IPs

```text
10.10.10.1
10.10.10.2
```

Used for BGP peering between OCI and the customer router.

---

## Shared Secret (PSK)

```text
Authentication Key
```

Must match on both OCI and the VPN device.

---

## IKE Version

```text
IKEv2
```

Used for secure VPN negotiation.

---

## NAT-T

```text
AUTO
```

Allows IPSec traffic to pass through NAT devices.

---

## Tunnel Status

```text
DOWN
```

Expected because no real VPN device exists at the configured CPE IP address.

---

# Interview One-Liner

> OCI Site-to-Site VPN uses IPSec tunnels and BGP dynamic routing to securely connect on-premises networks with OCI. OCI automatically generates tunnel parameters such as Oracle ASN, Customer ASN, PSK, IKE version, and tunnel interface IPs, which are then configured on the customer VPN device to establish secure connectivity.

now click on 

<img width="1677" height="797" alt="image" src="https://github.com/user-attachments/assets/9c1666a5-5741-43c2-8f28-85156558906f" />

click on create content

<img width="1537" height="787" alt="image" src="https://github.com/user-attachments/assets/24b6be0a-ef92-4d8f-8b0b-0c03b4427b73" />

click on download

<img width="1531" height="787" alt="image" src="https://github.com/user-attachments/assets/cdaab45c-73d5-4cc6-a413-3aeae6b61b2a" />

<img width="1915" height="982" alt="image" src="https://github.com/user-attachments/assets/3bba9526-0a3b-4a7c-a309-c2223fd725a0" />


# OCI IPSec VPN - CPE Configuration Helper

## Overview

The **CPE Configuration Helper** is an OCI feature that automatically generates vendor-specific VPN configuration details. This eliminates the need for network engineers to manually collect IPSec tunnel parameters.

The generated configuration document can be shared directly with the Network Team for configuring on-premises VPN devices such as:

- Palo Alto
- Cisco ASA
- FortiGate
- Juniper SRX

---

# Production Workflow

```text
OCI Team
    |
    | Create IPSec VPN
    |
    ↓
CPE Configuration Helper
    |
    ↓
Generate Configuration Content
    |
    ↓
Send to Network Team
    |
    ↓
Network Team Configures Firewall
    |
    ↓
Tunnel UP
    |
    ↓
BGP UP
```

---

# What Happens When You Click "Create Content"?

OCI generates a vendor-specific configuration document based on the selected CPE vendor and platform.

### Example

```text
Vendor           : Palo Alto
Platform/Version : PAN-OS 8.0.0
```

OCI automatically creates configuration guidance tailored for the selected firewall platform.

---

# Information Included in the Generated Configuration

The generated document typically contains:

```text
Oracle VPN Public IP (Tunnel 1)
Oracle VPN Public IP (Tunnel 2)

Pre-Shared Key (PSK)

Oracle ASN
Customer ASN

Tunnel Interface IP Addresses

IKE Version

Phase 1 Parameters

Phase 2 Parameters

Encryption Algorithms

Hashing Algorithms

Security Association Lifetimes
```

These parameters are required by the Network Team to configure the customer VPN device.

---

# What Information Is Shared with the Network Team?

In most organizations, the entire generated configuration document is shared with the Network Team.

At a minimum, the following details are provided:

```text
Oracle VPN Public IP Addresses

Pre-Shared Key (PSK)

Oracle ASN

Customer ASN

Tunnel Interface IP Addresses

Encryption Parameters

IKE Configuration

IPSec Parameters
```

---

# What Does the Network Team Do?

After receiving the configuration details, the Network Team configures the on-premises firewall.

---

## Step 1: Create VPN Gateway

The Oracle VPN public IP address is configured as the remote peer.

```text
Peer IP = Oracle VPN Public IP
```

---

## Step 2: Configure IPSec Tunnel

The same Pre-Shared Key generated by OCI is configured on the firewall.

```text
PSK = Same Shared Secret
```

---

## Step 3: Configure BGP

BGP peering is configured using the Oracle and Customer ASNs.

```text
Local ASN = 65001

Peer ASN = 31898
```

---

## Step 4: Configure Tunnel Interfaces

Tunnel endpoint IP addresses are configured on the firewall.

```text
Local Tunnel IP  = 10.10.10.1

Peer Tunnel IP   = 10.10.10.2
```

---

# When Will the Tunnel Become UP?

The IPSec tunnel will establish successfully only when all critical parameters match on both sides.

```text
PSK Match

IKE Parameters Match

Encryption Parameters Match

ASN Configuration Match

Tunnel Interface IPs Match
```

Once all settings are correctly configured:

```text
Phase 1 = UP

Phase 2 = UP

IPSec Tunnel = UP

BGP Session = UP
```

---

# Real Production Example

```text
OCI VPN Gateway
     |
     | IPSec Tunnel
     |
Oracle VPN Public IP
     |
---------------------------
         Internet
---------------------------
     |
     |
Customer Firewall
(Palo Alto / Cisco / FortiGate)
     |
On-Premises Network
```

After successful tunnel establishment:

```text
On-Premises Network
        ↕
     IPSec VPN
        ↕
OCI DRG
        ↕
VCN
        ↕
OCI Resources
```

---

# Interview Question

### Q: What information do you share with the Network Team after creating an OCI IPSec VPN?

### Answer

> After creating the IPSec VPN connection, I use the CPE Configuration Helper to generate vendor-specific configuration details. I share the generated document with the Network Team, which includes Oracle VPN public IP addresses, pre-shared keys (PSK), Oracle ASN, Customer ASN, tunnel interface IP addresses, IKE settings, IPSec parameters, and encryption details required to configure the on-premises firewall and establish secure connectivity with OCI.

---

# Key Takeaways

| Parameter | Purpose |
|------------|----------|
| Oracle VPN Public IP | Remote VPN endpoint in OCI |
| Pre-Shared Key (PSK) | Authentication between VPN peers |
| Oracle ASN | OCI BGP Autonomous System Number |
| Customer ASN | On-Premises BGP Autonomous System Number |
| Tunnel Interface IPs | Used for BGP peering |
| IKE Version | VPN negotiation protocol |
| Encryption Parameters | Secure tunnel establishment |
| Phase 1 & Phase 2 Settings | IPSec security association configuration |

---

# Summary

The **CPE Configuration Helper** simplifies VPN deployment by automatically generating vendor-specific firewall configuration details. These details are shared with the Network Team, who configure the on-premises VPN device. Once both sides are configured with matching parameters, the IPSec tunnel and BGP session become operational, enabling secure communication between OCI and the on-premises environment.



Interview Question
Q. What information do you provide to the Network Team for configuring an OCI Site-to-Site VPN?

Answer:

After creating the IPSec VPN and generating the CPE Configuration Helper document, I provide the Network Team with Oracle VPN public IP addresses, pre-shared keys, Oracle ASN, Customer ASN, tunnel interface IP addresses, routing type, IKE version, and IPSec security parameters. The Network Team uses these details to configure the on-premises firewall and establish secure connectivity with OCI.

Real Production Flow (End-to-End)
Create DRG
      ↓
Create CPE
      ↓
Create IPSec VPN
      ↓
Generate CPE Configuration Helper
      ↓
Send Configuration to Network Team
      ↓
Configure Palo Alto / Cisco / FortiGate
      ↓
Phase 1 UP
      ↓
Phase 2 UP
      ↓
IPSec Tunnel UP
      ↓
BGP Session UP
      ↓
Routes Learned
      ↓
OCI ↔ On-Prem Connectivity Established



# OCI Site-to-Site VPN - Interview Notes

## 1. What is BGP?

**BGP (Border Gateway Protocol)** is a dynamic routing protocol used to automatically exchange routes between OCI and the on-premises network.

Instead of manually adding routes, BGP learns and advertises routes dynamically, making it the preferred option for production environments.

**Interview Answer:**

> BGP is a dynamic routing protocol that automatically exchanges network routes between OCI DRG and the customer network. It eliminates manual route management and provides better scalability and failover capabilities.

---

## 2. What is ASN?

**ASN (Autonomous System Number)** is a unique identifier used by BGP routers.

During BGP peering, each router identifies itself using its ASN.

Example:

```text
OCI DRG ASN      : 31898
Customer ASN     : 65001
```

**Interview Answer:**

> ASN is a unique number assigned to a routing domain. In BGP, routers use ASN values to identify themselves and establish routing relationships with neighboring routers.

---

# IPSec VPN Routing Types

OCI Site-to-Site VPN supports three routing options.

---

## 1. BGP Dynamic Routing

### Description

Routes are automatically exchanged between OCI and the customer network using BGP.

No need to manually update routes when new networks are added.

### Advantages

- Automatic route learning
- Better scalability
- Faster failover
- Recommended for production environments

### Interview Answer

> BGP Dynamic Routing is the most commonly used routing method in production. Routes are exchanged automatically between OCI DRG and the customer router using BGP, reducing manual administration and improving scalability.

---

## 2. Static Routing

### Description

Routes are manually configured on both OCI and the customer firewall/router.

No route exchange occurs automatically.

### Advantages

- Simple configuration
- Suitable for small environments

### Limitations

- Manual route maintenance
- Difficult to scale

### Interview Answer

> In Static Routing, routes are manually configured on both sides of the VPN connection. It is suitable for small environments but becomes difficult to manage as the network grows.

---

## 3. Policy-Based Routing

### Description

Traffic is routed based on predefined encryption policies.

The firewall defines which source and destination networks should be encrypted and sent through the VPN tunnel.

### Usage

Typically used with older VPN devices that do not support route-based VPNs or BGP.

### Limitations

- Less flexible
- More complex to manage
- Not preferred for modern deployments

### Interview Answer

> Policy-Based Routing uses encryption policies to determine which traffic should traverse the VPN tunnel. It is mainly used with legacy VPN devices and is generally less flexible than route-based VPN solutions.

---

# Why Are Two IPSec Tunnels Created?

OCI automatically creates:

```text
Tunnel 1
Tunnel 2
```

for redundancy and high availability.

If one tunnel fails, traffic can continue through the second tunnel.

### Interview Answer

> OCI creates two IPSec tunnels by default to provide redundancy and high availability. If one tunnel goes down, the second tunnel can continue carrying traffic with minimal disruption.

---

# What Information Is Shared with the Network Team?

After creating the VPN, OCI generates a CPE Configuration Helper document.

It contains:

```text
Oracle VPN Public IPs
Pre-Shared Keys (PSK)
Oracle ASN
Customer ASN
Tunnel Interface IPs
IKE Version
Encryption Parameters
```

### Interview Answer

> After creating the IPSec VPN, I generate the CPE Configuration Helper document and share it with the Network Team. They use the provided VPN, BGP, and security parameters to configure the on-premises firewall.

---

# What Is a Pre-Shared Key (PSK)?

PSK is the secret key used by both VPN endpoints for authentication.

Example:

```text
MyVPN@12345
```

The same key must be configured on OCI and the customer firewall.

### Interview Answer

> A Pre-Shared Key is used to authenticate VPN peers during tunnel establishment. Both OCI and the customer firewall must use the same PSK; otherwise, the tunnel will not come up.

---

# What Is IKEv2?

IKE (Internet Key Exchange) is the protocol used to establish and negotiate IPSec VPN tunnels.

OCI commonly uses:

```text
IKEv2
```

### Advantages

- More secure
- Better performance
- Improved stability

### Interview Answer

> IKEv2 is used to negotiate and establish secure IPSec tunnels between OCI and customer VPN devices. It provides better security and reliability compared to earlier versions.

---

# Quick Interview Summary

```text
DRG
 ↓
Attach VCN
 ↓
Create CPE
 ↓
Create IPSec VPN
 ↓
Choose BGP Dynamic Routing
 ↓
Configure ASN and Tunnel IPs
 ↓
OCI Creates Two Tunnels
 ↓
Generate CPE Configuration Helper
 ↓
Share with Network Team
 ↓
Firewall Configuration
 ↓
IPSec UP
 ↓
BGP UP
 ↓
OCI ↔ On-Prem Connectivity Established
```









