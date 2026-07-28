# ☁️ Remote Backend Setup using OCI Object Storage

## 📌 Overview
In Terraform, the **State File (`terraform.tfstate`)** is the heart of Infrastructure as Code (IaC). By default, Terraform stores the state file locally on the developer's laptop. However, storing state locally is risky, non-collaborative, and unsafe for production environments.

To overcome these challenges, we configured a **Remote Backend** using **Oracle Cloud Infrastructure (OCI) Object Storage** (via S3 Compatible API) to store our state files securely and centrally in the cloud.

---

## 🎯 Why Remote Backend? (Industry Best Practice)

In real-world enterprise environments, infrastructure is managed by team members and CI/CD pipelines, not isolated individual laptops.

| Local State File (Anti-Pattern) | Remote Backend (Production Standard) |
| :--- | :--- |
| ❌ High risk of accidental deletion/corruption | ✅ High availability & automatic backups in OCI Object Storage |
| ❌ Team members cannot collaborate safely | ✅ Centralized single source of truth for the entire team |
| ❌ Plain-text sensitive secrets on local disk | ✅ Encrypted at rest in OCI with Role-Based Access Control |
| ❌ No version history tracking | ✅ Object Versioning supported for disaster recovery |

---

## 🏗️ Architecture & Configuration Steps

### Step 1: Manual Bucket Creation in OCI Console
Before configuring Terraform, we manually created a dedicated, secure Object Storage bucket via OCI Console to hold our state file.

* **Bucket Name:** `swiggy-tf-state-bucket`
* **Storage Tier:** Standard
* **Security:** Private (No public access allowed)

<!-- 📸 SCREENSHOT PLACEHOLDER 1 -->
> 🖼️ **[INSERT SCREENSHOT HERE: OCI Console showing swiggy-tf-state-bucket created under Object Storage]**

<img width="1917" height="572" alt="image" src="https://github.com/user-attachments/assets/e23cd5b2-2baa-4ec0-ad9e-0053e042701e" />
<img width="1591" height="742" alt="image" src="https://github.com/user-attachments/assets/d7dcb41b-e854-4628-9475-63cf80ae2ce5" />


---

### Step 2: Customer Secret Keys Setup (S3 Compatibility)
Since OCI Object Storage supports **S3 Compatible APIs**, we generated **Customer Secret Keys** in OCI IAM Console. This provides an `Access Key` and `Secret Key` that allow Terraform's native S3 backend plugin to authenticate seamlessly with Oracle Cloud.

---

### Step 3: Terraform Code Configuration (`backend.tf`)

We configured the `s3` backend block inside our `terraform` configuration, pointing the custom S3 endpoint to our OCI Object Storage region.

```
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    null = {
      source  = "hashicorp/null"
      version = "~> 3.0"
    }
  }

  backend "s3" {
    bucket                      = "swiggy-tf-state-bucket"
    key                         = "dev/terraform.tfstate"
    region                      = "ap-mumbai-1"
    endpoint                    = "https://<your-tenancy-namespace>.compat.objectstorage.ap-mumbai-1.oraclecloud.com"
    skip_region_validation      = true
    skip_credentials_validation = true
    skip_requesting_account_id  = true
    skip_metadata_api_check     = true
    force_path_style            = true
  }
}

```

🖼️ [INSERT SCREENSHOT HERE: VS Code / Code Editor showing backend.tf and main.tf code]

<img width="1682" height="572" alt="image" src="https://github.com/user-attachments/assets/c35f1e83-5e74-4470-99f9-04d8e032d763" />

<img width="792" height="213" alt="image" src="https://github.com/user-attachments/assets/27b33230-7426-4a62-8830-c029f39c72a8" />



🧪 Verification & Execution
To initialize and migrate our local state to OCI Remote Backend, we executed the standard initialization and application workflow:

# 1. Export OCI Customer Secret Credentials in local terminal
~~~
export AWS_ACCESS_KEY_ID="<YOUR_OCI_ACCESS_KEY>"
~~~

~~~
export AWS_SECRET_ACCESS_KEY="<YOUR_OCI_SECRET_KEY>"
~~~

# 2. Re-initialize Terraform to migrate state backend
~~~
terraform init -reconfigure
~~~

# 3. Apply infrastructure change
~~~
terraform apply
~~~


🖼️ [INSERT SCREENSHOT HERE: Terminal output showing successful 'terraform apply' with 1 resource added]

🚀 Final Result in OCI Console
After running terraform apply, Terraform automatically uploaded the terraform.tfstate file inside the dev/ folder of our OCI Object Storage bucket.

State File Path: swiggy-tf-state-bucket/dev/terraform.tfstate

🖼️ [INSERT SCREENSHOT HERE: OCI Object Storage Console showing the 'dev/terraform.tfstate' file inside the bucket]

<img width="1592" height="697" alt="image" src="https://github.com/user-attachments/assets/d64e64b4-3f59-4744-9df3-bd74486a5bcc" />

<img width="1587" height="646" alt="image" src="https://github.com/user-attachments/assets/30468117-1a5d-40f3-b6a8-77f0d67ce540" />



### 🔑 Customer Secret Key Navigation & Key Breakdown

#### 📌 Navigation Path
1. Top Right Profile Icon $\rightarrow$ **User Settings** *(or Identity & Security $\rightarrow$ Users $\rightarrow$ Select User)*
2. Scroll down to **Resources** (bottom left menu) $\rightarrow$ Select **Customer Secret Keys**
3. Click **Generate Secret Key** $\rightarrow$ Enter Description/Name $\rightarrow$ Click **Generate**
4. Copy the generated **Secret Key** immediately *(Note: It will only be displayed once!)*

<img width="1961" height="860" alt="image" src="https://github.com/user-attachments/assets/465901fb-10ee-4081-82b2-03362e385fc0" />


---

#### 💡 Access Key vs. Secret Key Overview
* **Access Key (Access Key ID):** Acts as the public identifier. It remains visible in the OCI Console under the *Customer Secret Keys* table for reference.
* **Secret Key:** Acts like a private password for S3 API compatibility, CLI tools, and automation scripts. It is displayed only once upon generation.

> ⚠️ **Security Note:** Blur or obscure sensitive keys before publishing screenshots to public repositories.




## 🔒 State Locking Concept & Handling
### What is State Locking?

State Locking prevents concurrent execution of terraform apply or terraform plan by multiple developers or pipeline runs. If two people modify the same infrastructure simultaneously, the state file can become corrupted.

### How State Locking is Handled:
When terraform apply starts, Terraform acquires a Lock on the state file.

If another user attempts an apply during this time, Terraform returns an error:

Error acquiring the state lock.

Once the deployment completes successfully, the lock is automatically released.

### What to do during a Stale Lock Issue?
If an execution crashes unexpectedly (e.g., system failure, network drop), a Stale Lock might remain. To resolve this:

Verify no active deployments are running.

Get the LOCK_ID from the error message.

Force unlock the state file:
~~~
terraform force-unlock <LOCK_ID>
~~~

Command to get namespace

~~~
oci os ns get

~~~

Command to get complete **endpoint**

~~~
echo "https://$(oci os ns get --query "data" --raw-output).compat.objectstorage.$(oci iam region-subscription list --query "data[0].\"region-name\"" --raw-output).oraclecloud.com"
~~~


<img width="1497" height="225" alt="image" src="https://github.com/user-attachments/assets/4ec26ea7-e4a2-40c7-b956-7f7914f72273" />

### 📑 Next Steps
### Add CI/CD Pipeline via GitHub Actions to fully automate terraform plan and terraform apply on Git push.