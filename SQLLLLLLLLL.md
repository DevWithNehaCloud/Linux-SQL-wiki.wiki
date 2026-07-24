# Swiggy Dev Spoke Network Planning


# Requirement Analysis

The objective of this activity is to design and deploy a **Spoke Network** in OCI using the **Hub-and-Spoke Architecture Model**. The Hub VCN is already available, and a new Spoke VCN needs to be created to host application workloads in a secure and scalable manner.

| Component | Requirement |
|------------|-------------|
| **Architecture** | Implement a Hub-and-Spoke Network Model in OCI |
| **Existing Setup** | Hub VCN already exists and is managed separately |
| **New Requirement** | Create a dedicated Spoke VCN for the Dev environment |
| **VCN Type** | Private application network (Spoke Network) |
| **Compartment** | `Swiggy-Dev-Network` |
| **VCN Name** | `spoke-dev-vcn` |
| **VCN CIDR** | `10.0.1.0/24` |
| **CIDR Planning Constraint** | CIDR must not overlap with the Hub VCN CIDR |
| **Reason for CIDR Selection** | Hub VCN already uses `10.0.0.0/24`; therefore, Spoke VCN uses `10.0.1.0/24` to avoid overlapping and routing conflicts |
| **Subnet Type** | Private Application Subnet |
| **Subnet Name** | `app-subnet` |
| **Subnet CIDR** | `10.0.1.0/26` |
| **Current Capacity Requirement** | Support approximately 60 application instances |
| **Future Planning** | Reserve IP space for two future subnets (30 IPs and 15–20 IPs respectively) |
| **Route Table** | Create Route Table but keep Route Rules empty for now |
| **Gateway Requirement** | No Internet Gateway, NAT Gateway, Service Gateway, or DRG at this stage |
| **Security Requirement** | Allow SSH (TCP Port 22) for testing and administration |
| **Ingress Rule** | Allow SSH (TCP 22) only from trusted internal networks: Hub VCN (10.0.0.0/24) and Spoke VCN (10.0.1.0/24) |
| **Egress Rule** | Default outbound access |
| **Tagging Requirement** | Use Defined Tags for governance and cost tracking |
| **Naming Standard** | Follow meaningful and consistent naming conventions |
| **Deployment Method** | Terraform Advanced Modular Approach |
| **Terraform Design** | Reusable Module + Environment-specific Configuration |
| **Scalability Goal** | Network should support future subnet expansion without redesign |

---

## Expected Outcome

At the end of the implementation, the following OCI resources should be created:

- One Spoke VCN (`spoke-dev-vcn`)
- One Private Application Subnet (`app-subnet`)
- One Route Table (without Route Rules)
- One Security List (with SSH access for testing)
- Defined Tags for resource governance and cost tracking
- Modular Terraform code that can be reused across multiple environments

---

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
<img width="1021" height="622" alt="image" src="https://github.com/user-attachments/assets/c7bbf5ef-99de-427e-8b06-ea8171e4b827" />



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
<img width="1017" height="627" alt="image" src="https://github.com/user-attachments/assets/203ac82a-86b7-4c02-b543-8383ca8539c5" />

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
<img width="1025" height="472" alt="image" src="https://github.com/user-attachments/assets/5bd4af29-feff-41df-8924-bc543c1aa725" />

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

## Enterprise Address Space

The organization reserved the CIDR block
10.0.0.0/16 for future network expansion.

All Hub and Spoke VCNs are allocated from this address space.

Where is 10.0.0.0/16 configured?

It is not configured as a resource in OCI. It is part of the network planning and address management strategy. Individual VCN CIDRs such as 10.0.0.0/24 and 10.0.1.0/24 are carved out from the planned enterprise address space 10.0.0.0/16.


# Network Planning Methodology

Before implementing any cloud network, it is important to follow a structured planning approach to ensure scalability, security, and efficient resource utilization.

## 1. Gather Requirements and Constraints

- Understand business, application, security, and connectivity requirements.
- Identify organizational standards, compliance requirements, and existing network dependencies.
- Determine current and future growth expectations.

## 2. Assess Available IP Address Space

- Review the organization's existing IP addressing strategy.
- Identify available address ranges for cloud deployment.
- Ensure sufficient address space is reserved for future workloads and environments.

## 3. Select an Appropriate VCN CIDR Block

- Choose a CIDR range that does not overlap with existing on-premises networks, other cloud environments, or future planned networks.
- Consider long-term expansion requirements when selecting the CIDR block.

## 4. Design Subnets Using VLSM

**VLSM (Variable Length Subnet Masking)** allows network administrators to create subnets of different sizes based on actual host requirements rather than allocating the same subnet size everywhere.

### Benefits of VLSM

- Optimizes IP address utilization.
- Reduces IP address wastage.
- Allows subnet sizing based on workload requirements.
- Preserves address space for future expansion.
- Improves overall network scalability.

### Example

| Subnet | Required Hosts | CIDR | Available IPs |
|----------|---------------|--------|--------------|
| App Subnet | 60 | /26 | 64 |
| DB Subnet | 30 | /27 | 32 |
| Management Subnet | 15 | /28 | 16 |

Instead of allocating equal-sized subnets, VLSM assigns subnet sizes according to actual requirements, resulting in more efficient IP utilization.

## 5. Allocate Subnet CIDRs Strategically

- Assign CIDR ranges to public and private subnets.
- Keep sufficient unallocated space for future subnet creation.
- Reserve address space for future applications, environments, and growth.

## 6. Plan Network Components

Design and configure the required networking resources:

- Route Tables
- Security Lists
- Network Security Groups (NSGs)
- Internet Gateway (IGW)
- NAT Gateway
- Service Gateway
- Dynamic Routing Gateway (DRG)
- Load Balancers (if required)

Define traffic flow and security boundaries between network segments.

## 7. Validate the Network Design

Before implementation, verify that:

- No CIDR overlap exists.
- IP addresses are efficiently utilized.
- Routing paths are properly configured.
- Security controls meet requirements.
- The design supports scalability and high availability.
- Future expansion can be accommodated without major redesign.

## Key Objective

A planning-first approach helps create a secure, scalable, and maintainable cloud network architecture. Proper upfront design minimizes future network rework, prevents IP addressing conflicts, optimizes IP address utilization through VLSM, and aligns with enterprise cloud networking best practices.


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

<img width="317" height="397" alt="image" src="https://github.com/user-attachments/assets/fd0b0cf9-fb80-4dfe-9d40-085becffb20b" />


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


## dev/provider.tf
~~~
provider "oci" {

  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaacxrxza63ajbfdhvukzuxpv4y3oksxh256migpqx6lazpbbejuuga"
  user_ocid        = "ocid1.user.oc1..aaaaaaaa5m4rn7uj5exypqxsz54tmkqctcuzd7o4ehy2f35flcdzznncw77a"
  private_key_path = "./privkey.pem"
  fingerprint      = "4c:bb:0e:8b:6e:b1:df:51:59:bf:c6:e3:60:2c:d6:29"
  region           = "us-ashburn-1"
}
~~~

## dev/variables.tf

~~~

variable "compartment_id" {
  type = string
}

variable "network_map" {

  type = map(object({

    vcn_name            = string
    vcn_cidr            = string

    subnet_name         = string
    subnet_cidr         = string

    route_table_name    = string
    security_list_name  = string
    ssh_source_1 = string
    ssh_source_2 = string

  }))
}

~~~

## dev/terraform.tfvars


~~~
compartment_id = "ocid1.compartment.xxxxxxxxxxxxxxxxxxxxxxxxx"

network_map = {

  spoke-app-network = {

    vcn_name           = "spoke-dev-vcn"

    vcn_cidr           = "10.0.0.0/24"

    subnet_name        = "spoke-dev-app-subnet"

    subnet_cidr        = "10.0.0.0/26"

    route_table_name   = "spoke-dev-route-table"

    security_list_name = "spoke-dev-security-list"

    ssh_source_1 = "10.0.0.0/24"

    ssh_source_2 = "10.0.1.0/24"

  }

}
~~~
## dev/network.tf

~~~
module "network_module" {

  for_each = var.network_map

  source = "../network_module"

  compartment_id = var.compartment_id

  vcn_name = each.value.vcn_name

  vcn_cidr = each.value.vcn_cidr

  subnet_name = each.value.subnet_name

  subnet_cidr = each.value.subnet_cidr

  route_table_name = each.value.route_table_name

  security_list_name = each.value.security_list_name
        ssh_source_1 = each.value.ssh_source_1

        ssh_source_2 = each.value.ssh_source_2

}

~~~

## dev/outputs.tf

~~~
output "network_details" {

  value = {

    for k, v in module.network_module :

    k => {

      vcn_id           = v.vcn_id
      subnet_id        = v.subnet_id
      route_table_id   = v.route_table_id
      security_list_id = v.security_list_id

    }

  }

}
~~~

## network_module/variables.tf

~~~

variable "compartment_id" {
  type = string
}

variable "vcn_name" {
  type = string
}

variable "vcn_cidr" {
  type = string
}

variable "subnet_name" {
  type = string
}

variable "subnet_cidr" {
  type = string
}

variable "route_table_name" {
  type = string
}

variable "security_list_name" {
  type = string
}

variable "ssh_source_1" {
  description = "Hub VCN CIDR"
  type        = string
}

variable "ssh_source_2" {
  description = "Spoke VCN CIDR"
  type        = string
}
~~~
## network_module/main.tf
## VCN

~~~

resource "oci_core_vcn" "spoke_vcn" {

  compartment_id = var.compartment_id

  cidr_blocks = [
    var.vcn_cidr
  ]

  display_name = var.vcn_name

  dns_label = "spokedev"
}
~~~

## Route Table with no route rule
~~~
resource "oci_core_route_table" "spoke_rt" {

  compartment_id = var.compartment_id

  vcn_id = oci_core_vcn.spoke_vcn.id

  display_name = var.route_table_name

  #route_rules = []
}
~~~
## Security List

~~~
resource "oci_core_security_list" "spoke_sl" {

  compartment_id = var.compartment_id

  vcn_id = oci_core_vcn.spoke_vcn.id

  display_name = var.security_list_name

  ingress_security_rules {

  protocol = "6"

  source = var.ssh_source_1

  tcp_options {
    min = 22
    max = 22
  }
}

ingress_security_rules {

  protocol = "6"

  source = var.ssh_source_2

  tcp_options {
    min = 22
    max = 22
  }
}

  egress_security_rules {

    protocol = "all"

    destination = "0.0.0.0/0"

  }
}

~~~

## Private App Subnet

~~~

resource "oci_core_subnet" "app_subnet" {

  compartment_id = var.compartment_id

  vcn_id = oci_core_vcn.spoke_vcn.id

  cidr_block = var.subnet_cidr

  display_name = var.subnet_name

  prohibit_public_ip_on_vnic = true

  route_table_id = oci_core_route_table.spoke_rt.id

  security_list_ids = [
    oci_core_security_list.spoke_sl.id
  ]

  dns_label = "appsubnet"
}
~~~

## network_module/outputs.tf
~~~
output "vcn_id" {
  value = oci_core_vcn.spoke_vcn.id
}

output "subnet_id" {
  value = oci_core_subnet.app_subnet.id
}

output "route_table_id" {
  value = oci_core_route_table.spoke_rt.id
}

output "security_list_id" {
  value = oci_core_security_list.spoke_sl.id
}
~~~

## Terraform will create
~~~
Swiggy-Dev-Network
│
├── spoke-dev-vcn
│   CIDR: 10.0.0.0/24
│
├── spoke-dev-app-subnet
│   CIDR: 10.0.0.0/26
│
├── spoke-dev-route-table
│   Empty
│
└── spoke-dev-security-list
    TCP 22 Open

~~~

If tomorrow we need to create 5 more Spoke VCNs So without modifying the code, you'll just add a new entry to terraform.tfvars

## Now run the commands
### 1. Format
~~~
terraform fmt -recursive

~~~

### 2. Initialize
~~~
terraform init
~~~

### 3. validate
~~~
terraform validate
~~~

Expected:
Success! The configuration is valid.

### 4. Plan
~~~
terraform plan
~~~
If everything is good then output should be

Plan: 4 to add, 0 to change, 0 to destroy.

<img width="1506" height="295" alt="image" src="https://github.com/user-attachments/assets/fae6fbbf-13ac-4d78-841c-015504b99847" />

### 5. Apply

~~~
terraform apply
~~~
<img width="1559" height="386" alt="image" src="https://github.com/user-attachments/assets/02188278-0611-4f23-9b2b-e228c4697f01" />

### verifying in Console

<img width="1591" height="611" alt="image" src="https://github.com/user-attachments/assets/215ddebe-d932-4346-9d30-a712db0a7aa8" />

<img width="1595" height="601" alt="image" src="https://github.com/user-attachments/assets/ff08e160-2f03-4bfc-894f-02e60ada659b" />

<img width="1581" height="650" alt="image" src="https://github.com/user-attachments/assets/79465595-4b94-4051-96c6-833d48cb1a80" />

<img width="1582" height="671" alt="image" src="https://github.com/user-attachments/assets/2c2ae1c4-caab-4ee1-aa72-9e10a6670ccb" />

<img width="1632" height="739" alt="image" src="https://github.com/user-attachments/assets/96fa7681-9f91-462d-b89a-96bc5049de2b" />




## Terraform Formatting Commands

### `terraform fmt`

Formats Terraform configuration files only in the **current directory**.

### `terraform fmt -recursive`

Formats Terraform configuration files in the **current directory and all nested subdirectories**.

### Why Use `-recursive`?

The `-recursive` option is commonly used in **modular Terraform projects** where code is distributed across multiple folders and modules. It ensures consistent formatting throughout the entire Terraform codebase with a single command.

### Example

```bash
terraform fmt
```

Formats files only in the current folder.

```bash
terraform fmt -recursive
```

Formats files in the current folder and all subfolders.

### Interview Answer

> `terraform fmt` formats Terraform configuration files only in the current directory, whereas `terraform fmt -recursive` formats Terraform files in the current directory as well as all nested subdirectories. The recursive option is commonly used in modular Terraform projects to maintain consistent formatting across the entire codebase.

# Tagging Strategy

## Objective

After provisioning the complete Hub-and-Spoke network infrastructure using Terraform Advanced Modular Approach, Defined Tags were implemented to support:

- Cost Tracking
- Resource Governance
- Resource Identification
- Standardized Resource Management

---

## Defined Tag Namespace

Namespace:

```text
CloudOps
```

Defined Tags:

| Tag Key | Value |
|----------|----------|
| Environment | Dev |
| Project | Swiggy |

---

## Why Defined Tags?

Defined Tags were chosen instead of Free-Form Tags because:

- Centrally managed and governed
- Enforces standardization
- Supports cost tracking and reporting
- Prevents inconsistent tag values
- Recommended for enterprise environments

---

## Tag Namespace and Tag Definition Creation

Before implementing tags through Terraform, a Defined Tag Namespace and Tag Definitions were created in OCI Console.

A tag namespace named `CloudOps` was created, followed by the creation of defined tag keys such as `Environment` and `Project`. These tags were later referenced in Terraform and applied consistently across all network resources for governance and cost tracking purposes.

<img width="1917" height="789" alt="image" src="https://github.com/user-attachments/assets/7897054a-7e66-4761-a79d-a316e27ca65d" />

<img width="1316" height="622" alt="image" src="https://github.com/user-attachments/assets/d44f343d-125b-4dfd-9c31-f3e4331cefff" />

<img width="1226" height="607" alt="image" src="https://github.com/user-attachments/assets/031ff558-2d40-4acc-a9c4-c19090c08b11" />



## Terraform Tagging Design

A common tagging strategy was implemented using Terraform Locals.

### locals.tf

```hcl
locals {
  common_tags = {
    "CloudOps.Environment" = "Dev"
    "CloudOps.Project"     = "Swiggy"
  }
}
```

---

**Note:-** No Tag Namespace OCID or Tag Definition OCID was required during the Terraform implementation. Terraform automatically recognized the existing Defined Tag Namespace (CloudOps) and Tag Keys (Environment, Project) in OCI and applied them to the resources using the configured defined_tags block.


<img width="845" height="595" alt="image" src="https://github.com/user-attachments/assets/6f416e81-416c-4940-a2d9-c06510c16d98" />


## Why Locals?

Without locals, the same tags would need to be defined repeatedly for every resource.

Using locals provides:

- Centralized tag management
- Reusable configuration
- Reduced code duplication
- Easier maintenance

Tags are defined once and reused across all resources.

---

## Resources Tagged

The following OCI resources were tagged:

| Resource |
|-----------|
| VCN |
| Subnet |
| Route Table |
| Security List |

Implementation:

```hcl
defined_tags = var.defined_tags
```

---

<img width="1196" height="567" alt="image" src="https://github.com/user-attachments/assets/e0d69fbb-5836-4616-87fe-4ebcca6698a8" />

<img width="1211" height="585" alt="image" src="https://github.com/user-attachments/assets/52174f46-96df-42af-b45a-855250fa8b4b" />

## Now attaching tag to all 4 resources VCN,RT,SL,Subnet

<img width="1455" height="682" alt="image" src="https://github.com/user-attachments/assets/cb1280a7-4b7d-4b2a-8730-6bde66aec7c3" />

<img width="562" height="396" alt="image" src="https://github.com/user-attachments/assets/10e7f44d-e562-410a-8f69-f3cc2516da97" />


## Module Integration

Tags were passed from the environment layer to the reusable network module.

Flow:

```text
locals.tf
    ↓
network.tf
    ↓
network_module
    ↓
OCI Resources
```

---

## Result

All network resources were successfully tagged with:

```text
CloudOps.Environment = Dev
CloudOps.Project     = Swiggy
```

Tags have been successfully attached to all four resources. Below is the screenshot for the VCN. Similar tags can also be verified on the Route Table, Security List, and Subnet resources.

<img width="1587" height="591" alt="image" src="https://github.com/user-attachments/assets/71295d7d-63d9-4de0-b18a-befad131682c" />


This enables:

- Cost allocation by project
- Environment-wise resource identification
- Consistent governance across infrastructure
- Future scalability for Test, UAT, and Prod environments

# Cost Tracking Strategy

Defined Tags are used to categorize resources for cost analysis.

Current Tags:

```text
CloudOps.Environment = Dev
CloudOps.Project     = Swiggy
```

Benefits:

- Track project-specific spending
- Filter resources by environment
- Simplify cost reporting
- Improve governance and accountability

Future environments such as Test, UAT, and Prod can reuse the same tagging framework.

## Code Push to GitHub Repository

After completing the Terraform implementation, the entire project was pushed to the GitHub repository.

Before pushing the code, a `.gitignore` file was created to exclude sensitive files from version control. The following files were ignored:

~~~
touch .gitignore
~~~

~~~
vi .gitignore
~~~
copy and paste this

~~~
# Terraform State Files
*.tfstate
*.tfstate.*

# Sensitive Provider Configuration
provider.tf

# Key Information
privkey.pem
~~~
and then press esc:wq!

~~~
cat .gitignore
~~~

it will show all the files that you have ignored

- `provider.tf`
- `*.tfstate` and `*.tfstate.*`
- `privkey.pem`

then run all the commands
~~~
git init
~~~
~~~
git add .
~~~
~~~
git status
~~~
~~~
git commit -m "Initial commit: Swiggy Infrastructure with Advanced Modular Terraform"
~~~
~~~
git branch -M main
~~~
~~~
git remote add origin <GitHub-Repository-URL>
~~~
~~~
git remote -v
~~~
~~~
git push -u origin main
~~~

Since the Git credential helper was already configured as `store`, the previously saved GitHub credentials were reused. Therefore, no additional username or Personal Access Token (PAT) was required during the push operation.

~~~
git config --global credential.helper
~~~

output should be **store** if the credentials are already stored

Finally, all Terraform modules, environment-specific configurations, and supporting files were successfully pushed to the GitHub repository.

> **Repository:** `https://github.com/DevWithNehaCloud/Swiggy_Infrastructure`

<img width="1192" height="417" alt="image" src="https://github.com/user-attachments/assets/82e02591-e0df-4e66-8ecc-3cd67335ad1e" />

<img width="1226" height="596" alt="image" src="https://github.com/user-attachments/assets/d4590851-5679-429f-895f-68aa5062902d" />


















