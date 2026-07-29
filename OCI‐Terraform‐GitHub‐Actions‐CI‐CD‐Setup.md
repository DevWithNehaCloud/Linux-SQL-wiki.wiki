# 🚀 OCI Terraform CI/CD Pipeline via GitHub Actions: Complete Guide

This guide details the step-by-step process of setting up an automated CI/CD pipeline using **GitHub Actions** to deploy Infrastructure as Code (IaC) via **Terraform** on **Oracle Cloud Infrastructure (OCI)**.

---

## 📌 Executive Summary & Architecture Workflow

### What is CI/CD for Infrastructure?
* **CI (Continuous Integration):** Automatically verifies code syntax (`terraform validate`) and creates an execution plan (`terraform plan`) every time code is pushed to the repository.
* **CD (Continuous Deployment):** Automatically applies the changes (`terraform apply`) to create, update, or destroy OCI cloud resources without running manual terminal commands.

### Workflow Process:
1. Developer pushes Terraform code changes to GitHub repository.
2. GitHub Actions runner spins up a temporary virtual environment.
3. Runner authenticates with OCI using encrypted GitHub Repository Secrets.
4. Runner executes `terraform init`, `terraform plan`, and `terraform apply`.
5. Terraform updates cloud resources and persists the state file in remote Object Storage.

---

## ⚙️ Phase 1: OCI Console Setup (Authentication Credentials)

Before configuring GitHub Actions, create the required OCI API keys and User OCIDs for authentication.

### Step 1: Generate User API Key in OCI
1. Log in to your **OCI Console**.
2. Click on Profile Icon (top right) ➔ **User Settings**.
3. Under **Resources** (bottom left), click **API Keys**.
4. Click **Add API Key**.
5. Select **Generate API Key Pair**, download both **Private Key** (`.pem`) and **Public Key**.
6. Click **Add**.

📸 [SCREENSHOT: OCI User Settings -> API Keys -> Add API Key Dialog]

### Step 2: Collect Required OCI Parameters
Copy and note down the following identifiers from your OCI Console:
* **User OCID:** Found under *User Settings* page.
* **Tenancy OCID:** Found under *Tenancy Details* page.
* **Fingerprint:** Generated automatically after adding the API key.
* **Region:** Your OCI home region identifier (e.g., `us-ashburn-1`, `ap-mumbai-1`).

📸 [SCREENSHOT: OCI User OCID and Fingerprint configuration details]

---

## 🔒 Phase 2: GitHub Repository Secrets Configuration

Never hardcode OCI credentials or private keys in code repositories. Store them as encrypted secrets in GitHub.

1. Open your target GitHub Repository (`Swiggy Infrastructure`).
2. Go to **Settings** ➔ **Secrets and variables** ➔ **Actions**.
3. Click **New repository secret** for each required variable below:

| Secret Name | Description / Value |
| :--- | :--- |
| `OCI_USER_OCID` | OCID of the OCI User |
| `OCI_TENANCY_OCID` | OCID of your Tenancy |
| `OCI_FINGERPRINT` | Fingerprint of the uploaded API key |
| `OCI_REGION` | Your OCI Region Code |
| `OCI_KEY_FILE` | Entire content of your downloaded Private Key (`.pem` file) |

📸 [SCREENSHOT: GitHub Repository -> Settings -> Secrets and Variables -> Actions -> Repository Secrets List]

---

## 📁 Phase 3: Repository Directory & Workflow Configuration

GitHub Actions requires workflow configuration files to be stored in a specific hidden directory: `.github/workflows/`.

### Step 1: Directory Structure
Create the following path in your repository root:
```
.
├── .github/
│   └── workflows/
│       └── main.yml
├── provider.tf
├── main.tf
├── variables.tf
└── terraform.tfvars

```
Step 2: Configure Terraform Remote Backend (provider.tf)
Ensure your state file is stored in a remote Object Storage bucket to retain state across runner instances.
~~~
terraform {
  required_version = ">= 1.3.0"
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = ">= 5.0.0"
    }
  }

  # Configured for S3-Compatible OCI Object Storage Backend
  backend "s3" {
    bucket                      = "your-oci-bucket-name"
    key                         = "swiggy-infra/terraform.tfstate"
    region                      = "us-ashburn-1" # Your region
    endpoint                    = "https://<namespace>.compat.objectstorage.<region>.oraclecloud.com"
    skip_region_validation      = true
    skip_credentials_validation = true
    skip_metadata_api_check     = true
    force_path_style            = true
  }
}

provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}
~~~

```
Step 3: Create GitHub Actions Workflow File (.github/workflows/main.yml)
Create or update .github/workflows/main.yml:

~~~
name: "OCI Terraform CI/CD Pipeline"

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

# Set working directory globally for your terraform code folder
defaults:
  run:
    working-directory: ./compute/dev   # 👈 Apne dev folder ka exact path yahan dalein

jobs:
  terraform:
    name: "Terraform Init, Plan & Apply"
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout Repository Code
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Setup OCI Private API Key File on Runner
      - name: Setup OCI Credentials
        run: |
          mkdir -p ~/.oci
          echo "${{ secrets.OCI_KEY_FILE }}" > ~/.oci/oci_api_key.pem
          chmod 600 ~/.oci/oci_api_key.pem

      # 3. Setup Terraform CLI
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.6.0"

      # 4. Terraform Init (Uses Customer Secret Keys for S3 Bucket)
      - name: Terraform Init
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: terraform init

      # 5. Terraform Format Check
      - name: Terraform Format
        run: terraform fmt -check

      # 6. Terraform Plan (Uses API Keys for OCI Resources)
      - name: Terraform Plan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          terraform plan \
            -var="tenancy_ocid=${{ secrets.OCI_TENANCY_OCID }}" \
            -var="user_ocid=${{ secrets.OCI_USER_OCID }}" \
            -var="fingerprint=${{ secrets.OCI_FINGERPRINT }}" \
            -var="region=${{ secrets.OCI_REGION }}" \
            -var="private_key_path=~/.oci/oci_api_key.pem"

      # 7. Terraform Apply
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          terraform apply -auto-approve \
            -var="tenancy_ocid=${{ secrets.OCI_TENANCY_OCID }}" \
            -var="user_ocid=${{ secrets.OCI_USER_OCID }}" \
            -var="fingerprint=${{ secrets.OCI_FINGERPRINT }}" \
            -var="region=${{ secrets.OCI_REGION }}" \
            -var="private_key_path=~/.oci/oci_api_key.pem"
~~~


      # 7. Terraform Apply (Runs only on Push to Main branch)
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: |
          terraform apply -auto-approve \
            -var="tenancy_ocid=${{ secrets.OCI_TENANCY_OCID }}" \
            -var="user_ocid=${{ secrets.OCI_USER_OCID }}" \
            -var="fingerprint=${{ secrets.OCI_FINGERPRINT }}" \
            -var="region=${{ secrets.OCI_REGION }}" \
            -var="private_key_path=~/.oci/oci_api_key.pem"

```
📸 [SCREENSHOT: VS Code / IDE showing file tree with .github/workflows/main.yml]

```
🧪 Phase 4: Execution & Verification
Step 1: Commit and Push Changes
Commit the pipeline code and push to main branch: (if your default branch in github is main)

git add .
git commit -m "feat: Add CI/CD pipeline for Swiggy Infrastructure"
git push origin main

```
```
Step 2: Verify Execution in GitHub Actions
Navigate to your GitHub Repository.

Click on the Actions tab.

Select the latest workflow run to view step-by-step logs (Checkout, Terraform Init, Terraform Plan, Terraform Apply).

📸 [SCREENSHOT: GitHub Actions Tab -> Green Checkmarks showing successful build and apply steps]

```
```
Step 3: Verify OCI Console
Check your OCI Console under targeted services (Compute Instances, VCNs, Storage) to confirm that resources were provisioned automatically.

📸 [SCREENSHOT: OCI Console showing newly created instances/resources]
```

💡 Troubleshooting & Best Practices Checklist

✅ Remote State Isolation: 
Always use a distinct state path (key = "project-name/terraform.tfstate") per repository to prevent accidental state overwrites.

✅ Node Version Warnings: 

Ensure actions/checkout@v4 and hashicorp/setup-terraform@v3 are used to prevent Node deprecation warnings.

✅ Secret Verification:

 If pipeline fails with Invalid Private Key or Authentication Error, re-check the OCI_KEY_FILE formatting inside GitHub Secrets (ensure headers -----BEGIN RSA PRIVATE KEY----- and -----END RSA PRIVATE KEY----- are included).

> ### 📝 Key Takeaways: OCI Authentication Credentials for Terraform & GitHub Actions
>
> When integrating **OCI + Terraform + GitHub Actions**, two distinct sets of credentials are required for two specific functions:
>
> 1. **Customer Secret Key (`Access Key` + `Secret Key`)**
>    * **Purpose:** Enables Terraform to read and write the `terraform.tfstate` file to an **OCI Object Storage Bucket** using the S3-compatible backend protocol.
>    * **Location in OCI:** `OCI Console` ➔ `User Settings` ➔ `Customer Secret Keys`
>
> 2. **API Signing Key (`Private Key .pem` + `Fingerprint`)**
>    * **Purpose:** Authenticates the **OCI Provider** to provision and manage cloud infrastructure resources (e.g., Compute Virtual Machines, VCNs, Subnets, Gateways).
>    * **Location in OCI:** `OCI Console` ➔ `User Settings` ➔ `API Keys`
>
> ---
>
> **💡 Summary:**
> The **Customer Secret Key** connects and locks your remote state file in the Object Storage Bucket, whereas the **API Signing Key** authorizes Terraform to physically build and modify resources inside your OCI tenancy.