# Refactoring Terraform Project – Hub & Spoke Network Architecture

## Overview

Initially, the Terraform project was designed to provision only a single Spoke VCN using a common network module.

### Initial Project Structure

```text
Swiggy_Infrastructure
│
├── dev
│   ├── network.tf
│   ├── variables.tf
│   ├── locals.tf
│   └── terraform.tfvars
│
└── network_module
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

The same module was responsible for provisioning:

- VCN
- Route Table
- Security List
- Subnet

Although this structure worked for a single Spoke VCN deployment, it was not suitable for a complete Hub-and-Spoke network architecture.

---

## Why Refactoring Was Required

As the project evolved toward a Hub-and-Spoke topology, separating Hub and Spoke resources into dedicated reusable modules became necessary.

This approach provides:

- Better code organization
- Improved maintainability
- Easier troubleshooting
- Reusability across environments
- Industry-standard Terraform design

---

## New Project Structure

The project was refactored into separate Hub and Spoke modules.

```text
Swiggy_Infrastructure
│
├── dev
│   ├── network.tf
│   ├── variables.tf
│   ├── locals.tf
│   └── terraform.tfvars
│
└── modules
    │
    ├── hub_network_module
    │   ├── vcn.tf
    │   ├── public_subnet.tf
    │   ├── private_subnet.tf
    │   ├── route_table.tf
    │   ├── public_security_list.tf
    │   ├── private_security_list.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── spoke_network_module
        ├── vcn.tf
        ├── subnet.tf
        ├── route_table.tf
        ├── security_list.tf
        ├── variables.tf
        └── outputs.tf
```

---

## Hub Network Module

A dedicated Hub Network module was created to provision Hub-specific resources.

### Resources Managed

- Hub VCN
- Public Subnet
- Private Subnet
- Route Table
- Public Security List
- Private Security List

### Hub Network CIDR Plan

| Resource | CIDR |
|-----------|-----------|
| Hub VCN | 10.0.0.0/24 |
| Public Subnet | 10.0.0.0/25 |
| Private Subnet | 10.0.0.128/25 |

---

## Spoke Network Module

The existing Spoke module was retained and continues to provision:

- Spoke VCN
- Application Subnet
- Route Table
- Security List

### Spoke Network CIDR Plan

| Resource | CIDR |
|-----------|-----------|
| Spoke VCN | 10.0.1.0/24 |
| App Subnet | 10.0.1.0/26 |

---

## Security List Segregation

To improve security and follow enterprise networking practices, separate Security Lists were created for Hub Public and Private Subnets.

### Public Security List

Allowed:

- SSH (22)
- HTTP (80)
- HTTPS (443)

### Private Security List

Allowed:

- SSH access only from internal network ranges

This separation provides better security control and future scalability.

---

## Environment Layer

The environment layer remains independent of the module layer.

Current Environment:

```text
dev
```

Future environments can be added easily:

```text
dev
test
uat
prod
```

without modifying reusable modules.

---

## Hub Network Deployment

A separate Hub Network module was introduced and integrated into the environment layer.

Example module call:

```hcl
module "hub_network" {

  source = "../modules/hub_network_module"

  compartment_id = var.hub_compartment_id

  vcn_name = "hub-vcn"

  vcn_cidr = "10.0.0.0/24"

  public_subnet_name = "hub-public-subnet"

  public_subnet_cidr = "10.0.0.0/25"

  private_subnet_name = "hub-private-subnet"

  private_subnet_cidr = "10.0.0.128/25"

  route_table_name = "hub-route-table"

  security_list_name = "hub-security-list"

  defined_tags = local.common_tags
}
```

---

## Terraform Validation

After refactoring the codebase:

```bash
terraform init
terraform validate
terraform plan
```

Terraform successfully validated the configuration and detected only the newly introduced Hub resources.

Validation Result:

```text
Success! The configuration is valid.
```

Plan Result:

```text
Plan: 5 to add, 0 to change, 0 to destroy.
```

This confirms:

- Existing Spoke resources remain untouched.
- Hub resources are managed independently.
- Module separation is working correctly.
- No existing infrastructure was modified.

---

## Benefits Achieved

### Reusability

Both Hub and Spoke modules can be reused across multiple environments.

### Scalability

Additional Spoke VCNs can be added without changing module logic.

### Maintainability

Hub and Spoke resources are isolated into dedicated modules.

### Enterprise Design

The project now follows a production-style Terraform architecture:

- Environment Layer
- Reusable Modules Layer
- Hub-and-Spoke Network Design

---

## GitHub Repository Update

After successful refactoring and validation, the updated Terraform codebase was committed and pushed to GitHub.

### Git Commands Used

```bash
git add .
git commit -m "Refactored project into Hub and Spoke reusable Terraform modules"
git push origin main
```

---

## Git Ignore Configuration

To prevent sensitive and unnecessary files from being uploaded to GitHub, a `.gitignore` file was configured.

### Ignored Files

```text
*.tfstate
*.tfstate.*
provider.tf
privkey.pem
```

### Purpose

- Terraform state files remain local.
- OCI credentials remain secure.
- Private key files are excluded from version control.
- Repository remains clean and production-ready.

---

## Git Credential Verification

Before pushing the code, Git credential storage was verified.

```bash
git config --global credential.helper
```

Output:

```text
store
```

Since credentials were already stored locally, GitHub did not prompt again for username or Personal Access Token during the push operation.

---

## GitHub Repository

The complete Terraform Hub-and-Spoke infrastructure codebase has been successfully pushed to the GitHub repository.

Repository Structure:

```text
Swiggy_Infrastructure
│
├── dev
└── modules
    ├── hub_network_module
    └── spoke_network_module
```

---

## Conclusion

The Terraform project was successfully transformed from a single-network deployment model into a modular Hub-and-Spoke architecture.

The new structure is:

- Modular
- Reusable
- Scalable
- Maintainable
- GitHub Version Controlled
- Industry Aligned

This implementation follows Infrastructure as Code (IaC) best practices and provides a solid foundation for future expansion of Hub-and-Spoke networking environments.