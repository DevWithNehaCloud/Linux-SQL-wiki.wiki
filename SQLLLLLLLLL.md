# Swiggy Dev Spoke Network Planning

## Objective

Before implementing the Hub-and-Spoke architecture using Terraform, proper network planning was performed to ensure:

- No CIDR overlap between Hub and Spoke networks
- Future scalability
- Clean IP address management
- Industry-standard network design
- Easy troubleshooting and routing

---

# Initial Requirement

The requirement was to create a new Spoke VCN for application workloads.

### IP Requirements

| Network Segment | Required IPs |
|---------------|-------------|
| App Subnet | 60 |
| Future Subnet 1 | 30 |
| Future Subnet 2 | 15-20 |
| Total | ~110 |

---

# Existing Hub Network

The Hub VCN was already created.

```text
Hub VCN
CIDR : 10.0.0.0/24
```

### Hub Subnet Design

```text
Hub VCN
10.0.0.0/24

256 IPs
│
├── Public Subnet
│   10.0.0.0/25
│   128 IPs
│
└── Private Subnet
    10.0.0.128/25
    128 IPs
```

---

# Enterprise Address Space (Umbrella CIDR)

The organization reserved:

```text
10.0.0.0/16
```

This serves as the enterprise address space from which all future VCNs will be allocated.

```text
10.0.0.0/16
│
├── Hub VCN
├── Dev VCN
├── Test VCN
├── UAT VCN
├── Prod VCN
└── Future VCNs
```

---

# Why We Did NOT Use 10.0.0.0/24 Again

Initially it might appear logical to use:

```text
Spoke VCN = 10.0.0.0/24
```

However, the Hub VCN is already using:

```text
10.0.0.0/24
```

This creates CIDR overlap.

---

## CIDR Overlap Example

### Hub

```text
10.0.0.50
```

### Spoke

```text
10.0.0.50
```

Now both networks can contain the same IP address.

The router cannot uniquely identify the destination network.

This results in:

- Routing ambiguity
- Communication failures
- IP conflicts
- Hub-Spoke connectivity issues

This condition is known as:

```text
CIDR Overlapping
```

---

# Industry Rule

Hub and Spoke VCNs must never have overlapping CIDR ranges.

### Incorrect

```text
Hub VCN   = 10.0.0.0/24

Spoke VCN = 10.0.0.0/24
```

❌ CIDR Overlap

---

### Correct

```text
Hub VCN   = 10.0.0.0/24

Spoke VCN = 10.0.1.0/24
```

✅ No Overlap

---

# Why We Selected 10.0.1.0/24

The Hub VCN already consumed:

```text
10.0.0.0/24
```

The next logical non-overlapping network block inside the enterprise CIDR space is:

```text
10.0.1.0/24
```

This keeps the addressing plan clean and scalable.

---

# Could We Have Used 10.1.0.0/24?

Yes.

```text
Hub VCN   = 10.0.0.0/24

Spoke VCN = 10.1.0.0/24
```

This is technically valid.

However, it creates a less organized addressing scheme.

Most organizations prefer sequential network allocation.

---

# Why Not 10.0.0.1/24?

Because:

```text
10.0.0.1
```

is not a new network.

It is simply a host IP inside:

```text
10.0.0.0/24
```

Example:

```text
Network:
10.0.0.0/24

Hosts:
10.0.0.1
10.0.0.2
10.0.0.3
...
10.0.0.254
```

Therefore:

```text
10.0.0.1/24
```

still belongs to:

```text
10.0.0.0/24
```

and cannot be used as a separate VCN CIDR.

---

# Final VCN Design

```text
Enterprise CIDR
10.0.0.0/16
│
├── Hub VCN
│   10.0.0.0/24
│
├── Dev Spoke VCN
│   10.0.1.0/24
│
├── Test Spoke VCN
│   10.0.2.0/24
│
├── UAT Spoke VCN
│   10.0.3.0/24
│
└── Prod Spoke VCN
    10.0.4.0/24
```

---

# Why We Chose /24

The total requirement was approximately:

```text
60 + 30 + 20 = 110 IPs
```

Available CIDR options:

| CIDR | Total IPs |
|--------|----------|
| /25 | 128 |
| /24 | 256 |
| /23 | 512 |

### /25

```text
128 IPs
```

Possible, but leaves very little room for future expansion.

---

### /23

```text
512 IPs
```

Too large for the current requirement.

---

### /24

```text
256 IPs
```

Provides sufficient space while keeping the network manageable.

Therefore:

```text
10.0.1.0/24
```

was selected.

---

# Subnet Planning

## App Subnet

Requirement:

```text
60 IPs
```

CIDR options:

| CIDR | IPs |
|--------|-----|
| /27 | 32 |
| /26 | 64 |

Selected:

```text
10.0.1.0/26
```

Provides:

```text
64 IPs
```

---

## Future Subnet 1

Requirement:

```text
30 IPs
```

Selected:

```text
10.0.1.64/27
```

Provides:

```text
32 IPs
```

---

## Future Subnet 2

Requirement:

```text
15-20 IPs
```

Possible options:

### Option A

```text
/28
```

Provides:

```text
16 IPs
```

Risk of running out of addresses.

---

### Option B

```text
/27
```

Provides:

```text
32 IPs
```

Offers future growth.

Selected:

```text
10.0.1.96/27
```

---

# Final Network Layout

```text
Dev Spoke VCN
10.0.1.0/24

256 IPs
│
├── App Subnet
│   10.0.1.0/26
│   64 IPs
│
├── Future Subnet 1
│   10.0.1.64/27
│   32 IPs
│
├── Future Subnet 2
│   10.0.1.96/27
│   32 IPs
│
└── Reserved For Future Growth
    10.0.1.128 - 10.0.1.255
```

---

# Design Justification

### Why did I choose 10.0.1.0/24 for the Spoke VCN?

> The Hub VCN was already using 10.0.0.0/24. To avoid CIDR overlap and maintain a clean addressing scheme within the enterprise address space (10.0.0.0/16), I selected the next available non-overlapping block, 10.0.1.0/24, for the Dev Spoke VCN. The /24 range provides sufficient address capacity for the current application subnet requirements while also allowing future subnet expansion.

---

# Key Takeaways

- Never create overlapping VCN CIDRs.
- Always plan VCNs from a larger enterprise CIDR block.
- Use sequential CIDR allocation for easier management.
- Size subnets based on current and future requirements.
- Leave sufficient address space for future growth.
- CIDR planning should be completed before Terraform implementation.


## Terraform Structure

## Terraform Directory Structure

```text
Swiggy_Infrastructure
├── dev
│   ├── provider.tf
│   ├── versions.tf
│   ├── network.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   └── outputs.tf
│
└── network_module
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### Directory Purpose

| Directory/File | Purpose |
|---------------|---------|
| dev | Environment-specific configuration |
| provider.tf | OCI Provider configuration |
| versions.tf | Terraform and provider version constraints |
| network.tf | Module invocation using for_each |
| variables.tf | Input variable definitions |
| terraform.tfvars | Environment-specific values |
| outputs.tf | Module outputs |
| network_module/main.tf | Creates VCN, Route Table, Security List, and Subnet |
| network_module/variables.tf | Module input variables |
| network_module/outputs.tf | Module output values |


<img width="1506" height="295" alt="image" src="https://github.com/user-attachments/assets/fae6fbbf-13ac-4d78-841c-015504b99847" />

<img width="1559" height="386" alt="image" src="https://github.com/user-attachments/assets/02188278-0611-4f23-9b2b-e228c4697f01" />
