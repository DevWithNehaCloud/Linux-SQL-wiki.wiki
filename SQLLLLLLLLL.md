## Hub and Spoke Network Design

## OCI Network Design

```text
Swiggy-Dev
│
├── Swiggy-Dev-Network
│   │
│   └── spoke-dev-vcn
│       │
│       ├── CIDR
│       │   └── 10.0.0.0/24
│       │
│       ├── Route Table
│       │   └── spoke-dev-route-table
│       │
│       ├── Security List
│       │   └── spoke-dev-security-list
│       │
│       └── App Subnet
│           └── 10.0.0.0/26
│
└── Swiggy-Dev-Compute-Storage
```


## CIDR Planning

VCN CIDR
10.0.0.0/24

App Subnet
10.0.0.0/26

Future Subnet-1
10.0.0.64/27

Future Subnet-2
10.0.0.96/27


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
```