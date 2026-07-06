Infrastructure as Code (IaC) Migration: Static Modules to Dynamic for_each Approach
This document outlines the transition of our Compute Infrastructure provisioning from a Static Multi-Module Approach to an Advanced Dynamic Modular Approach using Terraform maps and for_each loops.

1. Old Architecture vs. New Architecture
📂 Old Structure (Static/Manual Approach)
In our previous setup, if we wanted to deploy multiple instances, we had to declare separate module blocks for each instance.

compute_service/
├── dev/
│   ├── instance.tf          # Contained multiple manual 'module' blocks
│   ├── private_key.pem
│   ├── provider.tf
│   ├── terraform.tfstate
│   └── variables.tf
└── instance_module/
    ├── main.tf              # Base resource declaration
    └── variables.tf         # Input variables for single instance


📂 New Structure (Advanced Dynamic Approach)
Now, we have centralized our configuration data inside a .tfvars file and use a single module block driven by a loop.


compute_service/
├── dev/
│   ├── instance.tf          # Contains ONLY ONE module block with a 'for_each' loop
│   ├── terraform.tfvars     # NEW: Stores all instance configurations (Map data)
│   ├── variables.tf         # NEW: Defines the 'instance_map' variable type
│   ├── private_key.pem
│   ├── provider.tf
│   └── terraform.tfstate
└── instance_module/
    ├── main.tf              # Unchanged (reusable base)
    └── variables.tf


📌 [Insert Screenshot: Your new directory structure showing dev/terraform.tfvars and variables.tf]

2. Key Code Changes
A. The Input Data (dev/terraform.tfvars)
Instead of writing Terraform code for every new server, we now just add a new block of data (configuration) inside this file.



instance_map = {
  "web-server-01" = {
    instance_name = "dev-web-01"
    shape         = "VM.Standard.E4.Flex"
    memory        = "16"
    ocpus         = "2"
  },
  "db-server-01" = {
    instance_name = "dev-db-01"
    shape         = "VM.Standard.E4.Flex"
    memory        = "32"
    ocpus         = "4"
  }
}

What does terraform.tfvars do?
It acts as a pure data sheet. It doesn't contain logic; it only feeds values (like name, shape, memory) into the variables defined in Terraform.

B. The Variable Definition (dev/variables.tf)
We defined a complex variable type (map(object)) to accept the structured data from the .tfvars file.

variable "instance_map" {
  type = map(object({
    instance_name = string
    shape         = string
    memory        = string
    ocpus         = string
  }))
}

C. The Dynamic Dynamic Loop (dev/instance.tf)
Instead of duplicating module blocks, we use a single block that automatically scales based on the data provided in terraform.tfvars.


module "compute_instances" {
  source   = "../instance_module"
  for_each = var.instance_map

  # Pass data dynamically using each.value
  instance_name = each.value.instance_name
  shape         = each.value.shape
  memory        = each.value.memory
  ocpus         = each.value.ocpus
}

📌 [Insert Screenshot: Your new instance.tf and terraform.tfvars code side-by-side]


### 3. Why This Change? (Old vs. New Comparison)

| Feature | Old Approach (Static Modules) | New Approach (Dynamic `for_each`) |
| :--- | :--- | :--- |
| **Adding a New Instance** | Had to copy-paste the entire `module` block in `instance.tf`. | Just add a few lines of configuration in `terraform.tfvars`. |
| **Code Duplication** | High. `instance.tf` grew longer and messy with every new server. | Minimal and Clean. The configuration file size depends on infrastructure features, not on the number of instances you deploy. |
| **Performance** | Slower. Terraform had to evaluate multiple distinct module graphs. | **Much Faster.** Terraform treats it as a single resource map. |
| **Commands & Workflow** | Often required running `terraform init` again if module paths/configs shifted drastically. Plans were heavier. | **Standard Workflow.** Direct `terraform plan` and `apply` work seamlessly. No redundant inits. |


4. Summary of Benefits
DRY (Don't Repeat Yourself): The infrastructure code is decoupled from the data. Engineers only touch the data file (.tfvars) to scale infrastructure.

Blast Radius Reduction: Managing infrastructure as a map makes it easier for Terraform to identify exactly which instance is being added, updated, or destroyed without affecting others.

Easier Maintenance: Adding or removing an instance is now just a matter of adding or deleting a few lines of configuration in the terraform.tfvars file, without changing the core infrastructure code.