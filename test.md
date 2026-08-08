# AI - Re-Prepare Hub Resources Using Copilot Chat & Agent (Agent Optional)

> **Wiki Page** | Swiggy Infrastructure | Learning Journey & Implementation Process

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Objective](#2-objective)
3. [Repository Overview](#3-repository-overview)
4. [Installing and Enabling GitHub Copilot Agent](#4-installing-and-enabling-github-copilot-agent)
5. [Agent Workflow](#5-agent-workflow)
6. [Challenges Encountered](#6-challenges-encountered)
7. [Pull Request Workflow](#7-pull-request-workflow)
8. [Validation Process](#8-validation-process)
9. [Key Learnings](#9-key-learnings)
10. [Comparison Table](#10-comparison-table)
11. [Conclusion](#11-conclusion)

---

## 1. Introduction

### What is GitHub Copilot?

GitHub Copilot is an AI-powered coding assistant developed by GitHub and OpenAI. It is integrated directly into code editors (such as VS Code, JetBrains IDEs, and Neovim) and provides real-time code completions, suggestions, and entire code block generation based on natural language comments and existing code patterns. Copilot is trained on a vast corpus of publicly available code and can understand context within a file or across an open project.

Key capabilities:
- **Inline code completion** – Suggests the next line or block of code as you type.
- **Function generation** – Generates entire functions from a descriptive comment.
- **Language and framework awareness** – Understands Terraform HCL, Python, YAML, Bash, and many other languages.
- **Context awareness** – Reads surrounding code to provide relevant suggestions.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Copilot extension installed in VS Code, showing the Copilot icon in the status bar and an inline suggestion appearing in a `.tf` file.*

---

### What is GitHub Copilot Chat?

GitHub Copilot Chat is a conversational interface that allows developers to interact with Copilot using natural language prompts within the IDE. Unlike inline suggestions, Copilot Chat operates as a dedicated chat panel where you can ask questions, request explanations, get code reviews, and instruct Copilot to generate or modify code blocks.

Key capabilities:
- **Ask questions** – "What does this Terraform resource do?"
- **Generate code on demand** – "Write a Terraform module for an OCI VCN with two subnets."
- **Explain code** – Highlight a block and ask Copilot Chat to explain it.
- **Fix errors** – Paste an error message and ask for a fix.
- **Slash commands** – `/explain`, `/fix`, `/tests`, `/doc`.

Copilot Chat is **prompt-driven**, meaning the quality of output depends heavily on the specificity and clarity of the prompt you provide.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Copilot Chat panel open in VS Code, showing a prompt asking about the `network_module` and the AI response explaining the Terraform resources.*

---

### What is GitHub Copilot Agent?

GitHub Copilot Agent (also referred to as **Copilot Coding Agent** or **Copilot Workspace**) is an agentic AI feature that goes beyond single-turn prompts. Rather than answering one question at a time, the Copilot Agent:

1. **Reads and analyzes the entire repository** – It autonomously browses files, understands the project structure, and builds context.
2. **Plans the changes** – It creates a step-by-step plan before writing any code.
3. **Executes multi-step tasks** – It creates branches, writes code across multiple files, and opens pull requests.
4. **Iterates based on feedback** – You can review, comment, and ask the Agent to revise its work.

The Agent is accessible via GitHub Issues and Pull Requests (by mentioning `@copilot`) and through GitHub's web interface. It operates asynchronously and is especially powerful for tasks that span multiple files or require understanding the full project context.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Copilot Agent interface in the GitHub web UI, showing the Agent being invoked on an issue with the `@copilot` mention and the plan the Agent produced.*

---

### Difference Between Prompt Engineering and Agentic AI

| Aspect | Prompt Engineering (Copilot Chat) | Agentic AI (Copilot Agent) |
|---|---|---|
| **Interaction model** | Single-turn or multi-turn manual chat | Autonomous multi-step task execution |
| **Context gathering** | User must provide context in the prompt | Agent reads the full repository autonomously |
| **Code generation scope** | Typically one file or one function at a time | Can generate/modify multiple files simultaneously |
| **Planning** | No built-in planning step; driven by user intent | Produces an explicit plan before execution |
| **Repository changes** | User must manually apply suggestions | Agent creates a branch and opens a PR automatically |
| **Iteration** | User re-prompts to refine | User reviews Agent's PR; Agent iterates on comments |
| **Human effort** | Higher – user drives every step | Lower – user guides at a higher level |
| **Reliability** | Depends on prompt quality | Depends on task clarity and repository structure |

---

## 2. Objective

The primary objectives of this activity were:

### Re-create Hub VCN Terraform Resources Using AI

The **Spoke VCN** (`spoke-dev-vcn`, CIDR `10.0.1.0/24`) was already implemented in this repository using the `network_module`. The goal was to use GitHub Copilot (Chat and/or Agent) to generate equivalent **Hub VCN** Terraform resources (CIDR `10.0.0.0/24`) by leveraging the existing spoke implementation as a reference pattern.

Hub VCN resources to be generated:
- `oci_core_vcn` – Hub VCN (`hub-dev-vcn`, CIDR `10.0.0.0/24`)
- `oci_core_subnet` – Public and private subnets for the Hub
- `oci_core_route_table` – Hub route table
- `oci_core_security_list` – Public and private security lists for the Hub

### Understand Agentic AI Workflow

- Experience how the Copilot Agent autonomously analyzes an existing codebase.
- Understand the planning-and-execution loop that distinguishes agentic AI from prompt-based chat.
- Learn how to provide high-level requirements to an agent and review its output.

### Compare Prompt-based and Agent-based Approaches

- Evaluate when Copilot Chat (prompt engineering) is more appropriate.
- Evaluate when Copilot Agent (agentic workflow) provides more value.
- Document the trade-offs, challenges, and best practices for each approach in an Infrastructure as Code (IaC) context.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Issue created to track the Hub VCN generation task, showing the requirements listed and the `@copilot` mention to trigger the Agent.*

---

## 3. Repository Overview

### Repository Structure

```
Swiggy_Infrastructure/
├── dev/                         # Dev environment root module
│   ├── locals.tf                # Common defined tags (CloudOps tags)
│   ├── network.tf               # Module instantiation using for_each
│   ├── outputs.tf               # Outputs: VCN, subnet, route table, security list IDs
│   ├── terraform.tfvars         # Variable values for spoke-app-network
│   └── variables.tf             # Input variable declarations (compartment_id, network_map)
│
└── network_module/              # Reusable spoke network Terraform module
    ├── main.tf                  # Entry point (resources split into individual files)
    ├── vcn.tf                   # oci_core_vcn.spoke_vcn
    ├── public_subnet.tf         # oci_core_subnet.public_app_subnet
    ├── private_subnet.tf        # oci_core_subnet.private_app_subnet
    ├── route_table.tf           # oci_core_route_table.spoke_rt
    ├── public_security_list.tf  # oci_core_security_list.public_spoke_sl
    ├── private_security_list.tf # oci_core_security_list.private_spoke_sl
    ├── variables.tf             # All input variable declarations
    └── outputs.tf               # All output value declarations
```

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: VS Code Explorer panel showing the `Swiggy_Infrastructure` folder with the `dev/` and `network_module/` directories expanded, displaying all `.tf` files.*

---

### Existing Terraform Modules Explained

#### `dev/` – Root Module (Dev Environment)

The `dev/` directory is the **root Terraform module** for the development environment. It does not contain individual resource definitions; instead, it orchestrates the `network_module` by calling it with environment-specific values.

**`dev/locals.tf`** – Defines common OCI **defined tags** applied to all resources:
```hcl
locals {
  common_tags = {
    "CloudOps.Environment" = "Dev"
    "CloudOps.Project"     = "Swiggy"
  }
}
```

**`dev/variables.tf`** – Declares two input variables:
- `compartment_id` – The OCI compartment OCID where all resources are provisioned.
- `network_map` – A `map(object(...))` that allows multiple network configurations to be passed in, enabling the `for_each` loop in `network.tf`.

**`dev/network.tf`** – Calls the `network_module` using `for_each` over `var.network_map`, passing all required arguments. This pattern allows creating multiple spoke networks with a single module block.

**`dev/terraform.tfvars`** – Provides the actual values:
- Compartment OCID: `ocid1.compartment.oc1..aaaaaaaa3hwo6dzr2yiyi562quqsbusrg4jd5bozw4pjndlemocn3fmbrmka`
- One spoke network defined: `spoke-app-network` with VCN CIDR `10.0.1.0/24`

**`dev/outputs.tf`** – Exposes all resource IDs from the module, grouped by network key. This output is useful for referencing resources in other Terraform configurations (e.g., compute module, peering configuration).

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: `dev/terraform.tfvars` open in VS Code, highlighting the `spoke-app-network` block and the CIDR values.*

---

### `network_module/` – Spoke Network Module

The `network_module` is a **reusable Terraform module** that provisions a complete OCI spoke network. All resources are split into individual `.tf` files for clarity and maintainability.

| File | OCI Resource | Resource Name |
|---|---|---|
| `vcn.tf` | `oci_core_vcn` | `spoke_vcn` |
| `public_subnet.tf` | `oci_core_subnet` | `public_app_subnet` |
| `private_subnet.tf` | `oci_core_subnet` | `private_app_subnet` |
| `route_table.tf` | `oci_core_route_table` | `spoke_rt` |
| `public_security_list.tf` | `oci_core_security_list` | `public_spoke_sl` |
| `private_security_list.tf` | `oci_core_security_list` | `private_spoke_sl` |

**Security List Rules (both public and private):**
- **Ingress**: TCP port 22 (SSH) allowed from `ssh_source_1` (Hub VCN CIDR `10.0.0.0/24`) and `ssh_source_2` (Spoke VCN CIDR `10.0.1.0/24`)
- **Egress**: All protocols allowed to `0.0.0.0/0`

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: `network_module/vcn.tf` open in VS Code alongside `network_module/public_security_list.tf`, showing the resource definitions and variable references.*

---

### The `spoke_network_module` as a Reference

The existing `network_module` served as the **primary reference** for the Copilot Agent when generating Hub VCN resources. The Agent:
1. Read all files in the module to understand the resource naming conventions (e.g., `spoke_vcn`, `spoke_rt`, `public_spoke_sl`).
2. Understood the variable schema to determine what inputs the hub module would need.
3. Used the security list ingress rule pattern (SSH from Hub CIDR + Spoke CIDR) to construct equivalent Hub security rules.
4. Applied the same `dns_label`, `defined_tags`, and structural patterns to keep consistency across hub and spoke implementations.

---

## 4. Installing and Enabling GitHub Copilot Agent

### How Copilot Agent Was Accessed

GitHub Copilot Agent (Coding Agent) was accessed through the **GitHub.com web interface**. Unlike Copilot Chat which runs locally in an IDE, the Agent runs server-side and interacts directly with the GitHub repository.

**Access methods:**
1. **Via GitHub Issues** – Create an issue describing the task, then mention `@copilot` in the issue body or a comment. The Agent reads the issue and begins working autonomously.
2. **Via GitHub Pull Requests** – Ask `@copilot` to make changes from within a PR comment.
3. **Via GitHub Copilot interface** – Navigate to the Copilot tab in your GitHub organization or personal account settings and assign tasks directly.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub.com Issue page with the `@copilot` mention in the issue body, and the Copilot Agent's first response showing it has started analyzing the repository.*

---

### Agent Interface Overview

The Agent interface presents the following workflow stages visible in the GitHub UI:

1. **Thinking** – The Agent reads the repository, browses files, and builds context.
2. **Planning** – The Agent produces a numbered plan of changes it intends to make.
3. **Executing** – The Agent creates a branch, writes code, and commits changes.
4. **Pull Request** – The Agent opens a Draft PR with a description of all changes made.
5. **Review & Iterate** – You review the PR, add comments, and the Agent revises based on feedback.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Copilot Agent's planning output for the Hub VCN task, showing the list of files it planned to create (e.g., `hub/vcn.tf`, `hub/variables.tf`, `hub/network.tf`).*

---

### Repository Permissions and Requirements

For the Copilot Agent to operate on this repository, the following prerequisites were required:

| Requirement | Details |
|---|---|
| **GitHub Copilot subscription** | Copilot Individual, Business, or Enterprise plan with Agent access enabled |
| **Repository visibility** | The repository must be accessible to the Copilot Agent (public or Copilot-enabled private) |
| **Agent permissions** | Agent requires read access to browse code and write access to create branches and PRs |
| **GitHub Actions (optional)** | For CI validation workflows that can run `terraform validate` and `terraform plan` |
| **OCI Provider credentials** | Not required by the Agent itself; needed only for actual `terraform apply` execution |

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub repository Settings > Copilot section, showing that Copilot Agent access is enabled for the repository.*

---

## 5. Agent Workflow

### How the Agent Analyzed the Repository

When the task was assigned, the Agent performed autonomous repository analysis before writing a single line of code:

1. **Directory traversal** – The Agent listed all files in the repository, identifying the two key directories: `dev/` and `network_module/`.
2. **Reading the root module** – It read `dev/network.tf`, `dev/variables.tf`, `dev/terraform.tfvars`, and `dev/outputs.tf` to understand how the spoke module is invoked, what variables are passed, and what values are in use.
3. **Reading the network module** – It read every `.tf` file in `network_module/` to understand the resource structure, naming conventions, security rule patterns, and variable schema.
4. **Identifying the Hub CIDR** – The Agent noticed `ssh_source_1 = "10.0.0.0/24"` described as "Hub VCN CIDR" in `network_module/variables.tf` — confirming that the Hub VCN should use `10.0.0.0/24`.
5. **Building a plan** – Based on its analysis, the Agent produced a plan to create a new `hub/` directory mirroring the `network_module/` structure.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub Copilot Agent activity log in the PR, showing the files it read during the analysis phase (e.g., "Reading `dev/terraform.tfvars`", "Reading `network_module/vcn.tf`").*

---

### How Requirements Were Provided

Requirements were provided to the Agent through a **GitHub Issue** with a clear, structured description:

```
Title: Generate Hub VCN Terraform resources for the dev environment

Body:
Using the existing network_module as a reference, please create Hub VCN 
Terraform resources for the dev environment.

Requirements:
- Hub VCN name: hub-dev-vcn
- Hub VCN CIDR: 10.0.0.0/24
- Public subnet: hub-dev-public-subnet (10.0.0.0/26)
- Private subnet: hub-dev-private-subnet (10.0.0.64/26)
- Route table: hub-dev-route-table
- Public security list: hub-dev-public-security-list
- Private security list: hub-dev-private-security-list
- Follow the same file structure as network_module/
- Apply the same CloudOps defined tags as the spoke network
- SSH ingress from Hub CIDR (10.0.0.0/24) and Spoke CIDR (10.0.1.0/24)

@copilot please implement this
```

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The GitHub Issue showing the requirements text above, with the `@copilot` mention highlighted.*

---

### How Hub VCN Resources Were Generated

The Agent generated the following files based on its repository analysis and the provided requirements:

**New `hub/` directory:**

| File | Content |
|---|---|
| `hub/vcn.tf` | `oci_core_vcn.hub_vcn` with `dns_label = "hubdev"`, CIDR `10.0.0.0/24` |
| `hub/public_subnet.tf` | `oci_core_subnet.public_hub_subnet`, CIDR `10.0.0.0/26`, `prohibit_public_ip_on_vnic = false` |
| `hub/private_subnet.tf` | `oci_core_subnet.private_hub_subnet`, CIDR `10.0.0.64/26`, `prohibit_public_ip_on_vnic = true` |
| `hub/route_table.tf` | `oci_core_route_table.hub_rt` with no route rules initially |
| `hub/public_security_list.tf` | `oci_core_security_list.public_hub_sl` with SSH ingress from Spoke CIDRs |
| `hub/private_security_list.tf` | `oci_core_security_list.private_hub_sl` with SSH ingress from Spoke CIDRs |
| `hub/variables.tf` | Input variables matching the spoke module schema |
| `hub/outputs.tf` | Output values for all resource IDs |
| `hub/locals.tf` | CloudOps defined tags (Environment = "Dev", Project = "Swiggy") |
| `hub/network.tf` | Root module call using `for_each` on `var.hub_network_map` |
| `hub/terraform.tfvars` | Hub-specific variable values |

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The opened PR from Copilot Agent showing the "Files Changed" tab with all newly created files in the `hub/` directory, displayed as green additions.*

---

### How Code Was Reviewed and Refined

The review and refinement process was iterative:

1. **Initial PR review** – The PR diff was inspected to check resource names, CIDRs, DNS labels, and tag references.
2. **Identifying deviations** – Any resources that reused spoke-specific names (e.g., `spoke_vcn` instead of `hub_vcn`) were flagged.
3. **Commenting on the PR** – Inline comments were added on the PR pointing out the issues, and `@copilot` was mentioned to request fixes.
4. **Agent revision** – The Agent committed additional changes to the same branch, addressing each comment.
5. **Final validation** – After Agent revisions, the code was manually reviewed one more time before running `terraform validate`.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: A PR review comment on `hub/vcn.tf` pointing out that `dns_label` should be `"hubdev"` not `"spokedev"`, and the Agent's follow-up commit correcting the value.*

---

## 6. Challenges Encountered

### Challenge 1: Agent Initially Reused Spoke VCN Requirements

**Problem:** In the first iteration, the Agent generated Hub VCN code that reused Spoke VCN-specific values such as:
- `dns_label = "spokedev"` in `vcn.tf` instead of `"hubdev"`
- Resource logical names like `spoke_vcn`, `spoke_rt`, `public_spoke_sl` instead of `hub_vcn`, `hub_rt`, `public_hub_sl`
- VCN CIDR defaulting to `10.0.1.0/24` (Spoke CIDR) rather than `10.0.0.0/24` (Hub CIDR)

**Root Cause:** The Agent had strong pattern-matching to the existing spoke module and did not fully differentiate the Hub context when the initial requirements prompt was less explicit about renaming conventions.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: Initial PR showing `hub/vcn.tf` with `dns_label = "spokedev"` highlighted as an error in the review comment.*

---

### Requirement Correction Process

**Fix applied:** The issue description was updated with explicit naming requirements:

```
Additional clarification:
- All Terraform resource logical names must use "hub" prefix (e.g., hub_vcn, hub_rt)
- dns_label in vcn.tf must be "hubdev" (not "spokedev")
- Variable names in variables.tf must be hub-context names
- Do NOT copy-paste spoke resource names — rename all occurrences
```

After this clarification was added and `@copilot` was re-engaged in the PR comments, the Agent produced corrected code in a follow-up commit.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: Updated GitHub Issue showing the "Additional clarification" block, and the Agent's reply confirming it understood the corrections.*

---

### Challenge 2: Differences Between Generated Code and Repository Standards

**Problem:** The Agent-generated code, while functionally correct, had minor structural differences from the repository's existing patterns:
- Inconsistent blank line usage between resource blocks
- Some generated files included inline comments not present in spoke equivalents
- The `main.tf` file included resource definitions rather than the single comment `# Resources moved to individual files` used in the spoke module

**Fix applied:** Manual edits were made post-Agent to bring the code in line with the repository style. This highlighted the importance of human review even when using AI-generated code.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: Side-by-side diff view comparing `network_module/vcn.tf` (spoke) and `hub/vcn.tf` (hub) showing the style differences before manual cleanup.*

---

### Challenge 3: Terraform Command Execution Limitations

**Problem:** The Copilot Agent cannot execute Terraform commands (`terraform init`, `terraform validate`, `terraform plan`). This means:
- The Agent cannot verify that the generated HCL is syntactically valid.
- The Agent cannot check whether the OCI provider accepts the proposed resource configurations.
- Any provider-version or state-related errors will only surface when a human runs the commands locally or in CI.

This limitation is fundamental to the current architecture of agentic AI tools — they are **code generation** systems, not **execution** systems. Actual infrastructure changes require human authorization and access to OCI credentials.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: A comment in the PR noting that `terraform validate` must be run manually, along with the output of `terraform validate` showing `Success! The configuration is valid.`*

---

## 7. Pull Request Workflow

### Branch Creation

The Copilot Agent automatically created a dedicated branch for the Hub VCN changes. The branch naming convention followed the pattern:

```
copilot/hub-vcn-terraform-resources-<timestamp>
```

This branch isolation ensures that:
- The `main` branch remains stable during generation.
- Changes can be reviewed, tested, and refined before merging.
- Multiple agents or contributors can work on separate branches concurrently.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: GitHub repository's branch list showing the `copilot/hub-vcn-terraform-resources-...` branch alongside `main`.*

---

### Code Generation

All code was generated by the Agent in a single initial commit, followed by additional commits for corrections. The commit history on the Agent's branch looked like:

```
1. feat: generate Hub VCN Terraform resources based on network_module pattern
2. fix: rename spoke resource references to hub in vcn.tf and subnets
3. fix: update dns_label to hubdev and correct security list source CIDRs
```

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The commit history tab on the Agent's PR, showing all three commits with their messages and the Copilot bot as the author.*

---

### Pull Request Creation

The Agent automatically opened a Draft Pull Request with:
- **Title**: `feat: Add Hub VCN Terraform resources for dev environment`
- **Description**: A structured summary including what was created, which files were added, and what values were used.
- **Reviewers**: Automatically requested review from the repository owner.
- **Labels**: Applied `copilot` and `terraform` labels (if pre-configured in the repo).

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The opened PR header showing the title, the Draft PR badge, the Copilot bot as the author, and the PR description summarizing all created files.*

---

### Review Process

The PR review involved:
1. **Checking the Files Changed tab** – Reviewing every new file line by line.
2. **Verifying CIDRs and names** – Confirming Hub CIDR (`10.0.0.0/24`), subnet CIDRs, route table names, and security list names.
3. **Checking variable alignment** – Ensuring `variables.tf` and `terraform.tfvars` are consistent with the module's expected inputs.
4. **Verifying tag propagation** – Confirming `defined_tags = local.common_tags` is referenced in every resource.
5. **Leaving inline comments** – Flagging issues and requesting changes via `@copilot` mentions in review comments.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The PR review screen showing inline comments on specific lines in `hub/terraform.tfvars`, with suggested CIDR corrections.*

---

### Merge Process

Once all review comments were resolved and `terraform validate` passed:

1. The PR was marked **Ready for Review** (converted from Draft).
2. A final review approval was given.
3. The PR was merged using **Squash and Merge** or **Merge Commit** depending on the repository's merge strategy.
4. The Agent's branch was deleted post-merge.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The merged PR page showing the green "Merged" badge, the squash commit message, and the "Branch deleted" notification.*

---

## 8. Validation Process

### Why `terraform validate` and `terraform plan` Were Required

Even though the Copilot Agent generated syntactically plausible Terraform code, manual validation was essential for the following reasons:

| Validation Step | Purpose |
|---|---|
| `terraform init` | Downloads the OCI provider plugin and resolves module sources |
| `terraform validate` | Checks HCL syntax, variable references, and resource attribute validity |
| `terraform plan` | Performs a dry run showing all resources that would be created/modified/destroyed |
| `terraform apply` (deferred) | Actual resource provisioning — requires OCI credentials and deliberate approval |

**Common issues that `terraform validate` catches:**
- Missing required variables not covered by `terraform.tfvars`
- Incorrect attribute names for OCI resources (e.g., a misspelled `cidr_block` vs `cidr_blocks`)
- Circular resource dependencies
- Invalid `dns_label` format (OCI requires lowercase alphanumeric, max 15 chars)

**What `terraform plan` additionally reveals:**
- Whether a resource already exists in the state
- The exact OCID that will be assigned (not known at plan time, but counts are visible)
- Any provider-level validation errors for OCI-specific constraints

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: Terminal output of `cd hub && terraform init` followed by `terraform validate` showing `Success! The configuration is valid.`*

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: Terminal output of `terraform plan` showing a plan to create 6 new OCI resources (VCN, 2 subnets, route table, 2 security lists) with no existing resources to destroy.*

---

### Why the Agent Could Not Execute Terraform Commands

The Copilot Agent operates entirely within the **GitHub platform** — it reads repository files, writes code, and manages Git operations. It does not have:

- Access to a local execution environment where Terraform is installed.
- OCI API credentials (tenancy OCID, user OCID, private key, fingerprint, region).
- The ability to run shell commands against live cloud infrastructure.

This is a deliberate design choice for security reasons: an AI agent should not be able to autonomously modify production cloud infrastructure without explicit human authorization and credential control.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: A comment left on the PR explaining that Terraform commands must be run manually in the local environment or through a GitHub Actions pipeline with OCI credentials configured as secrets.*

---

### Importance of Manual Validation

Manual validation serves several critical purposes in an AI-assisted IaC workflow:

1. **Security** – Ensures no unintended resources are created, no overly permissive security rules are introduced.
2. **Cost awareness** – A Terraform plan reveals what billable resources will be provisioned.
3. **Correctness** – Catches naming conflicts, CIDR overlaps, and OCI-specific constraints.
4. **Compliance** – Verifies that defined tags follow organizational policies (e.g., `CloudOps.Environment`, `CloudOps.Project`).
5. **Learning** – Reading the plan output deepens understanding of what each Terraform resource actually does.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: A checklist in the PR description or review notes showing: ✅ `terraform validate` passed, ✅ Security rules reviewed, ✅ CIDRs verified, ✅ Tags confirmed, ⬜ `terraform apply` pending.*

---

## 9. Key Learnings

### Benefits of Agentic AI

- **Speed** – Generating a complete Hub VCN module (10+ files) took minutes rather than hours.
- **Consistency** – The Agent faithfully replicated the spoke module's structure, ensuring the Hub followed the same patterns.
- **Context awareness** – The Agent read the entire repository before writing code, avoiding assumptions that a standalone prompt would make.
- **Reduced boilerplate** – Standard patterns (variable declarations, output values, tag references) were generated automatically.
- **PR automation** – Branch creation, commit history, and PR opening were all handled without manual Git commands.

---

### Limitations of Agentic AI

- **No execution capability** – The Agent cannot run `terraform validate`, `terraform plan`, or `terraform apply`.
- **Pattern over-fitting** – The Agent may too closely follow existing patterns, requiring explicit instructions to deviate (e.g., renaming `spoke` to `hub`).
- **No cloud API awareness at runtime** – The Agent does not query the OCI API to check existing resources, CIDRs in use, or quota limits.
- **Iteration required** – First-generation output rarely matches the desired result exactly; review and correction cycles are expected.
- **Prompt sensitivity** – Vague requirements lead to vague code. Clear, structured requirements are essential for quality output.

---

### Importance of Human Review

Human review is not optional in an AI-assisted IaC workflow — it is a **critical control gate**:

- **Infrastructure mistakes are expensive** – Creating the wrong CIDR, security rule, or resource type in OCI can cause outages or security incidents.
- **AI cannot understand business context** – The Agent does not know which VCN is the Hub and which is the Spoke unless explicitly told. It also does not know organizational policies, compliance requirements, or team conventions.
- **Terraform state is sensitive** – An incorrect `terraform apply` can corrupt state or create orphaned resources that are difficult to clean up.
- **Security rules must be human-verified** – No AI-generated security list should be trusted without a human confirming ingress/egress rules match the intended network access policy.

---

### Infrastructure as Code Best Practices Reinforced

| Practice | Application in This Repository |
|---|---|
| **Modular design** | `network_module/` is a reusable module called from `dev/` via `for_each` |
| **Separation of concerns** | Each resource has its own `.tf` file for clarity and targeted edits |
| **Variable-driven configuration** | All environment-specific values are in `terraform.tfvars`, not hardcoded |
| **Defined tags for governance** | Every resource receives `CloudOps.Environment` and `CloudOps.Project` tags |
| **Output values for integration** | `outputs.tf` exposes all resource IDs for use by other modules |
| **Descriptive naming** | Resources follow a consistent `<environment>-<type>-<role>` naming pattern |
| **State isolation** | The `dev/` root module manages its own state, isolated from other environments |
| **Review before apply** | `terraform plan` is always run and reviewed before `terraform apply` |

---

## 10. Comparison Table

### Copilot Chat vs Copilot Agent

| Feature | GitHub Copilot Chat | GitHub Copilot Agent |
|---|---|---|
| **Interface** | IDE chat panel (VS Code, JetBrains) | GitHub web interface (Issues, PRs) |
| **Interaction style** | Conversational, turn-by-turn | Agentic, autonomous task execution |
| **Context gathering** | User provides context in the prompt | Agent reads the repository autonomously |
| **Scope of changes** | Single file or code block | Multiple files across the repository |
| **Planning** | No explicit plan; follows prompts | Produces a step-by-step plan before coding |
| **Branch & PR creation** | Manual (user copies suggestions to files) | Automatic (Agent creates branch and PR) |
| **Iteration** | User re-prompts to refine | User comments on PR; Agent re-commits |
| **Speed for multi-file tasks** | Slow (one file at a time) | Fast (all files in one autonomous run) |
| **Reliability** | High for small, focused tasks | Medium for complex tasks requiring nuance |
| **Execution capability** | None (generates code only) | None (generates code only) |
| **OCI/Terraform awareness** | Good (trained on Terraform syntax) | Good (trained on Terraform syntax) |
| **Learning curve** | Low (familiar chat UX) | Medium (requires understanding agentic workflow) |

---

### Use Cases

| Scenario | Recommended Tool |
|---|---|
| Explaining what a Terraform resource does | Copilot Chat |
| Generating a single new `.tf` file | Either (Chat is fine) |
| Creating a full new module with 10+ files | Copilot Agent |
| Fixing a syntax error in one file | Copilot Chat |
| Refactoring an entire module to a new structure | Copilot Agent |
| Writing inline documentation/comments | Copilot Chat |
| Creating a PR from scratch with branch management | Copilot Agent |
| Quick variable addition to an existing file | Copilot Chat |
| Learning what an unfamiliar codebase does | Copilot Chat |

---

### Advantages

**Copilot Chat advantages:**
- Immediate, real-time feedback within the IDE
- Works offline (after initial model download in some configurations)
- Precise, targeted control over exactly what is generated
- Lower risk of unintended changes

**Copilot Agent advantages:**
- Significant time savings for multi-file, multi-resource tasks
- Cross-file consistency enforced by full-context reading
- Built-in version control (branch + PR) for auditability
- Scalable to large codebase modifications

---

### Limitations

**Copilot Chat limitations:**
- Requires the user to manually apply, test, and commit each suggestion
- Context window limits: may not read the full repository in a single prompt
- Repeated prompting needed for multi-file tasks

**Copilot Agent limitations:**
- Cannot execute infrastructure commands (Terraform, AWS CLI, OCI CLI)
- May over-replicate existing patterns without sufficient differentiation
- Requires a GitHub.com-connected repository
- May generate more code than necessary if requirements are ambiguous
- Requires GitHub Copilot subscription with Agent feature access

---

## 11. Conclusion

This learning exercise demonstrated the practical application of GitHub Copilot Chat and Copilot Agent in an **Oracle Cloud Infrastructure (OCI) Terraform** context. By using the existing `network_module` (spoke VCN) as a reference, the Copilot Agent was able to autonomously analyze the repository, understand the naming conventions and structural patterns, and generate a complete set of Hub VCN Terraform resources.

**Key takeaways:**

1. **Agentic AI is a multiplier, not a replacement** – The Agent dramatically accelerated code generation but required human oversight to catch naming errors, CIDR mismatches, and style deviations.

2. **Requirements clarity is everything** – The Agent's output quality was directly proportional to the clarity of the requirements provided. Vague prompts produced vague code; structured, explicit requirements produced near-production-ready output.

3. **The human-in-the-loop is non-negotiable for IaC** – Infrastructure as Code changes have real-world consequences. Every Agent-generated file must be reviewed, validated with `terraform validate` and `terraform plan`, and approved by a knowledgeable engineer before any `terraform apply`.

4. **AI accelerates learning** – Using Copilot Chat to ask questions about the codebase accelerated understanding of OCI Terraform resources and module patterns, making this an effective learning tool in addition to a productivity tool.

5. **The future is hybrid** – The most effective workflow combines **Copilot Chat** for exploration and understanding with **Copilot Agent** for execution and code generation, with human engineers providing direction, review, and final authorization at each stage.

This repository now serves as a living example of AI-assisted Infrastructure as Code development, demonstrating both the power and the appropriate boundaries of agentic AI in cloud infrastructure management.

> 📸 **[SCREENSHOT PLACEHOLDER]**
> *Screenshot: The final merged PR page showing the complete Hub VCN implementation, the commit history, and the "Merged" badge — marking the successful completion of the AI-assisted IaC workflow.*

---

*This Wiki page was authored as part of the Swiggy Infrastructure learning journey. It documents the complete workflow of using GitHub Copilot Chat and Copilot Agent to generate OCI Terraform Hub VCN resources, using the existing spoke `network_module` as a reference.*

| Document Version | Date | Author | Notes |
|---|---|---|---|
| 1.0 | 2026-07-28 | DevWithNehaCloud | Initial publication |



