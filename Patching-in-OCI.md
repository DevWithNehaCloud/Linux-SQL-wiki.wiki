## What is Patching in OCI?

**Patching** is the process of applying updates, security fixes, bug fixes, and performance improvements to operating systems and software running on OCI compute instances.

Organizations perform patching regularly to keep servers secure, stable, and compliant with organizational security standards.

## Why Do We Use Patching?

- **Security Enhancement** – Fixes known vulnerabilities and protects systems from security threats.
- **Bug Fixes** – Resolves software defects and operational issues.
- **Performance Improvement** – Improves system stability and overall performance.
- **Compliance Requirements** – Helps meet security and regulatory standards.
- **Feature Updates** – Provides access to new enhancements and supported functionalities.
- **System Reliability** – Reduces the risk of failures caused by outdated packages and software.

## OCI OS Management Hub (OSMH)

In OCI, patching can be automated and centrally managed using **OS Management Hub (OSMH)**. It allows administrators to organize instances into groups, create patch jobs, schedule maintenance windows, monitor patch status, and maintain consistent patch levels across environments such as Dev, Test, and Production.

### Suggested Setup

| Instance | Purpose |
| :--- | :--- |
| `ol-dev-1` | Dev Group |
| `ol-dev-2` | Dev Group |
| `ol-test-1` | Test Group |

With this setup, you can:
* Onboard multiple instances
* Test grouping functionality
* Create separate Dev and Test groups
* Run group-level patch jobs
* Verify Work Requests

---

### Step 1: Create 3 Oracle Linux Instances
* **OS:** Oracle Linux 8/9
* **Shape:** VM.Standard.E4.Flex (1 OCPU, 6 GB RAM is sufficient)
* Can be kept in the same VCN
* Assign Public IPs to keep the setup straightforward

**Instance Names:**
* `ol-dev-1`
* `ol-dev-2`
* `ol-test-1`

---

### Step 2: Create Dynamic Group
* Navigate to: **Identity & Security** → **Domains** → **Dynamic Groups**
* **Rule:**
```text
ALL {instance.compartment.id = '<Compartment_OCID>'}
```
*(Alternatively, you can create rules targeting specific instance OCIDs)*

---

### Step 3: Create IAM Policy
* Create a compartment-level policy:
```text
Allow dynamic-group OSMH-DG to use osmh-managed-instances in compartment <compartment-name>
Allow dynamic-group OSMH-DG to read instances in compartment <compartment-name>
Allow dynamic-group OSMH-DG to use instance-agent-command-execution-family in compartment <compartment-name>
```

---

### Step 4: Enable Oracle Cloud Agent Plugins
* Navigate to: **Instance** → **Oracle Cloud Agent**
* **Enable:**
  * OS Management Hub Agent
  * Run Command
* Wait 5–10 minutes for initialization.

---

### Step 5: Open OS Management Hub
* Navigate to: **Menu** → **Compute** → **OS Management Hub**
* Check: **Managed Instances**
* All 3 instances should be visible and active.

---

### Step 6: Create Groups
* Navigate to: **OS Management Hub** → **Groups**

#### Dev Group
* Add:
  * `ol-dev-1`
  * `ol-dev-2`

#### Test Group
* Add:
  * `ol-test-1`

---

### Step 7: Check Available Updates
* Navigate to: **Managed Instance** → **View Updates**
* OSMH will display available packages and updates.

---

### Step 8: Create Patch Job
* Navigate to: **OS Management Hub** → **Jobs** → **Create Job**
* **Configuration:**
  * **Update Type:** Security Updates
  * **Target:** Dev Group
  * **Execution:** Run Now or Schedule Later

---

### Step 9: Schedule Job
* **Example:**
  * Every Sunday at 02:00 AM
  * Or run immediately for lab testing purposes.

---

### Step 10: Monitor Work Requests
* Navigate to: **OSMH** → **Jobs** → **Work Requests**
* **Verify lifecycle states:**
  * Accepted
  * In Progress
  * Succeeded

---

### Step 11: Validate
Log in to the instance and execute:
```bash
sudo dnf check-update
```
or
```bash
rpm -qa | tail
```
Verify that the updates are installed.

---

## create instances

<img width="1697" height="450" alt="image" src="https://github.com/user-attachments/assets/a3144022-9fe2-4bb3-95e7-81d9c1fec231" />



## create dynamic group

<img width="1917" height="606" alt="image" src="https://github.com/user-attachments/assets/d55698a0-d8e3-455f-8bc5-5ba5eb1fea61" />

<img width="1916" height="690" alt="image" src="https://github.com/user-attachments/assets/77384d98-16ab-4b77-8119-7a8ebbede43d" />

give the compartment OCID(in which your VM's are) and click on create

## create policy

<img width="1917" height="546" alt="image" src="https://github.com/user-attachments/assets/71e05b7b-2df2-4432-a187-e7dcac7df4ce" />

<img width="1661" height="557" alt="image" src="https://github.com/user-attachments/assets/17e62422-8a57-40bd-9141-43c5cc4ad46e" />

## first create profile

<img width="1924" height="762" alt="image" src="https://github.com/user-attachments/assets/8adcc26d-f436-443d-aeef-c92b7cb2da6b" />

<img width="1457" height="637" alt="image" src="https://github.com/user-attachments/assets/59fe55e0-4901-4814-8327-cc75af6a74ac" />

<img width="1917" height="637" alt="image" src="https://github.com/user-attachments/assets/73a5fb60-7740-4206-a7db-72151c4c52ab" />

<img width="1537" height="710" alt="image" src="https://github.com/user-attachments/assets/12dcd238-ab44-4385-9276-4aaa6979a4a8" />


## Enable Oracle Cloud Agent Plugins

Instance → Oracle Cloud Agent

Enable:

OS Management Hub Agent
Run Command

Wait 5–10 minutes.
by clicking on 3 dots enable it

<img width="1917" height="739" alt="image" src="https://github.com/user-attachments/assets/c345718e-04e9-417e-ba44-5b969e0a1b09" />

<img width="1917" height="880" alt="image" src="https://github.com/user-attachments/assets/4ed01eeb-8dd2-45da-b312-b6b29162ec60" />

go to every instances and enable it

“For new instances, we enable the OS Management Hub Agent during instance creation. If a Default Profile is configured for the required Oracle Linux version in that compartment, eligible new instances are automatically onboarded without manually setting the profile. For existing VMs, we use OCI CLI and Bash scripting to automate the agent enablement and bulk onboarding instead of configuring each VM manually.”

once enable

## Create a group

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/65384723-baae-4d36-8bd9-7be11dd82d0c" />

<img width="1917" height="502" alt="image" src="https://github.com/user-attachments/assets/eeab0d12-8bf7-420c-95b8-0e5b392a1c55" />

<img width="1917" height="582" alt="image" src="https://github.com/user-attachments/assets/04c24e10-37b7-496f-8797-fa09953b6c95" />

<img width="1055" height="397" alt="image" src="https://github.com/user-attachments/assets/6ed060b6-237f-4dc9-b234-3a932877d6eb" />

<img width="1542" height="721" alt="image" src="https://github.com/user-attachments/assets/85f6a80a-78f4-41b3-af76-0b6e162c91c1" />

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/8ffcc7b7-8699-4510-acb7-0127197e1db1" />

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/8d6ec291-019c-43e4-aeac-360603a145bc" />

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/8b511f15-5a04-407d-b590-550b5253ea01" />

<img width="1680" height="615" alt="image" src="https://github.com/user-attachments/assets/eaa4e58b-aed5-477b-abed-aa8ee3135764" />

## Create Patch Job

OS Management Hub → Jobs → Create Job

Select:

Update Type = Security Updates
Target = Dev Group

## Run Now or Schedule Later

<img width="1682" height="737" alt="image" src="https://github.com/user-attachments/assets/c4ab4745-503d-4a15-a4c2-093f0980810e" />

<img width="1910" height="641" alt="image" src="https://github.com/user-attachments/assets/62276a02-6b7a-4fc6-ba1a-13807b10939f" />

<img width="272" height="99" alt="image" src="https://github.com/user-attachments/assets/12e3d13d-70c0-49d5-bff3-2edb9914f111" />

<img width="1917" height="517" alt="image" src="https://github.com/user-attachments/assets/207a936b-5839-4af3-8e4e-2923c0cdc073" />

Step 10: Monitor Work Requests

OSMH → Jobs → Work Requests

Verify:

Accepted
In Progress
Succeeded

<img width="1917" height="711" alt="image" src="https://github.com/user-attachments/assets/8ace4a37-569a-4789-98f2-b6f6abbbaafa" />

<img width="1692" height="715" alt="image" src="https://github.com/user-attachments/assets/8d746844-f263-4326-b2ef-df891c3e1a93" />

##  Validate

## login on Instance :

~~~
sudo dnf check-update
~~~
OR
~~~
rpm -qa | tail
~~~

<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/4b693c8f-8385-4562-bbf8-039aaa3f05d8" />

<img width="642" height="252" alt="image" src="https://github.com/user-attachments/assets/0a8b316d-801b-425f-bf6a-496b43825f64" />


Check that updates are installed.


### Interview Summary 
"We created Oracle Linux instances, enabled the Oracle Cloud Agent and OS Management Hub plugin, configured the required IAM policies, and onboarded the instances into OSMH. After the instances appeared as managed instances, we created Dev and Test groups, checked available updates, and created patch jobs targeting specific groups. The jobs were scheduled during maintenance windows, monitored through Work Requests, and post-patch validation was performed to ensure application and service availability."

