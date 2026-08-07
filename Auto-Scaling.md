# Auto Scaling in OCI

## What is Auto Scaling?

Auto Scaling is a cloud capability that automatically adjusts the number of compute instances based on application demand and resource utilization.

When workload increases, Auto Scaling automatically launches additional instances (**Scale-Out**). When workload decreases, it automatically terminates unnecessary instances (**Scale-In**).

This helps maintain application performance while optimizing infrastructure costs.

---

# Why Do We Need Auto Scaling?

Without Auto Scaling, administrators would need to continuously monitor system performance and manually add or remove instances whenever workload changes.

Auto Scaling provides:

- Automatic response to workload changes
- Improved application availability
- Better user experience during traffic spikes
- Reduced operational effort
- Cost optimization by removing unused resources
- Faster scaling than manual intervention

---

# Vertical Scaling vs Horizontal Scaling

## Vertical Scaling (Scale-Up)

Vertical Scaling means increasing the capacity of an existing server by upgrading its resources.

### Example

Before:
- 1 OCPU
- 8 GB RAM

After:
- 2 OCPUs
- 16 GB RAM

### Advantages

- Easy to implement
- No changes required in application architecture

### Limitations

- Hardware limits exist
- May require instance restart
- Single point of failure remains

---

## Horizontal Scaling (Scale-Out)

Horizontal Scaling means increasing the number of servers instead of increasing the size of a single server.

### Example

Before:
- 1 Web Server

After:
- 5 Identical Web Servers

Traffic is distributed across all servers using a Load Balancer.

### Advantages

- High availability
- Better fault tolerance
- Supports large workloads
- No single server dependency

### Limitations

- More complex architecture
- Requires load balancing
- Session management may be needed

---

# Why Not Scale Manually?

Although administrators can manually add or remove instances, manual scaling has several challenges:

- Requires continuous monitoring
- Human intervention causes delays
- Not practical in large environments
- Traffic spikes can occur at any time
- Increased risk of operational mistakes

### Example

If website traffic suddenly increases at midnight, an administrator may not be available to immediately provision additional servers.

Auto Scaling handles this automatically without human intervention.

---

# Why Not Use Custom Scripts Instead of Auto Scaling?

Organizations can create custom scripts that monitor CPU utilization and launch or terminate instances.

However, custom scripts introduce additional challenges:

- Script development effort
- Ongoing maintenance
- Error handling complexity
- Monitoring integration requirements
- Security and access management
- Testing and troubleshooting overhead

OCI Auto Scaling is a fully managed service that already provides:

- Metric-based monitoring
- Automatic Scale-Out
- Automatic Scale-In
- Cooldown periods
- Policy-based scaling
- Integration with OCI Monitoring

Therefore, Auto Scaling is generally more reliable and easier to manage than custom-built scaling scripts.

---

# OCI Auto Scaling Workflow

1. Create a Custom Image.
2. Create an Instance Configuration.
3. Create an Instance Pool.
4. Create an Auto Scaling Configuration.
5. Define minimum, maximum, and initial instance counts.
6. Configure Scale-Out and Scale-In rules based on metrics such as CPU utilization.
7. OCI automatically adds or removes instances according to workload demand.

---

# Example

### Configuration

- Minimum Instances: 1
- Initial Instances: 1
- Maximum Instances: 5

### Scale-Out Rule

- CPU Utilization > 70%
- Add 1 Instance

### Scale-In Rule

- CPU Utilization < 20%
- Remove 1 Instance

### Result

Normal Load:
- 1 Instance Running

High Load:
- 2 → 3 → 4 → 5 Instances Running

Low Load:
- 5 → 4 → 3 → 2 → 1 Instance Running

This ensures optimal performance and cost efficiency.




## Vertical vs Horizontal Scaling

- **Vertical Scaling (Scale-Up):** In this approach, we increase the **shape/size** of an existing machine. For example, upgrading an instance from **1 OCPU / 8 GB RAM** to **2 OCPUs / 16 GB RAM**.

- **Horizontal Scaling (Scale-Out):** In this approach, we increase the **number of machines**. For example, instead of running a single instance, we run **five identical instances** to handle the workload.

The three steps you mentioned—**Custom Image → Instance Configuration → Instance Pool → Auto Scaling Configuration**—represent the standard OCI process for implementing **Horizontal Auto Scaling**.

---

## Step 1: Prerequisite (Create a Custom Image)

First, create a **Custom Image** from an existing instance so that all newly launched instances are identical.

1. In the OCI Console, navigate to **Compute > Instances**.
2. Click on your running source instance.
3. From the **More Actions** menu, select **Create Custom Image**.
4. Provide a name for the image and click **Create Custom Image**.
5. Wait until the image status changes to **Available** (this may take a few minutes).


<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/a13dd93b-fb8f-437a-894f-4e8845576729" />

<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/c8a007ef-ab9e-4a4d-8683-2bc6ebed1f90" />

<img width="1911" height="750" alt="image" src="https://github.com/user-attachments/assets/59c4fea8-b9fd-498c-bf71-49971a1e2408" />

## Step 2: Create an Instance Configuration

An **Instance Configuration** acts as a template that tells OCI how new instances should be created.

1. Navigate to **Compute > Instance Configurations**.
2. Click **Create Instance Configuration**.
3. Enter the configuration details:
   - **Name:** Provide a name for the configuration (e.g., `web-app-inst-config`).
   - **Compartment:** Select the appropriate compartment.
4. In the **Instance Creation** section:
   - **Image:** Select **Custom Image** and choose the image created in Step 1.
   - don't choose fault domain let oracle has to decide
   - **Shape:** Select the required shape (e.g., `VM.Standard.E4.Flex`).
   - **Networking:** Select the appropriate VCN and Subnet.
   - **SSH Keys:** Upload or paste your SSH public key.
5. Click **Create Instance Configuration**.

<img width="1919" height="687" alt="image" src="https://github.com/user-attachments/assets/f2ff879f-7d37-43fb-8c6b-9687684661d1" />

<img width="1917" height="727" alt="image" src="https://github.com/user-attachments/assets/936db222-e376-4d21-b3da-3cbb5eb41f5b" />

<img width="1917" height="712" alt="image" src="https://github.com/user-attachments/assets/e3947ac2-d9a5-4be0-9cb0-35c0c6f5fa9a" />

<img width="1642" height="587" alt="image" src="https://github.com/user-attachments/assets/ca502586-5689-43ca-8793-4543733ce1a2" />

## Step 3: Create an Instance Pool

An **Instance Pool** manages how many instances should run together and ensures the desired number of instances is maintained.

1. Navigate to **Compute > Instance Pools**.
2. Click **Create Instance Pool**.
3. Enter the pool details:
   - **Name:** Provide a name for the pool (e.g., `web-app-pool`).
   - **Instance Configuration:** Select the Instance Configuration created in Step 2.
   - **Number of Instances:** Specify the initial/base pool size (e.g., `1` or `2`).
   -  instance display formatter name ex.  web-app-server-${launchCount}
   -  instance host name formatter name ex.  web-app-host-${launchCount}
4. Configure the **Placement Options**:
   - **Availability Domain (AD):** Select the desired Availability Domain.
     - **Primary VCN & Subnet:** Select the appropriate VCN and Regional or AD-specific Subnet.
     - select fault domain, select all 3 FD
5. *(Optional)* If you want to distribute traffic across instances, configure the **Load Balancer** section and attach an existing Load Balancer.
6. Click **Create Instance Pool**.
7. Wait for the Instance Pool and its instances to reach the **Running** state.

<img width="1919" height="652" alt="image" src="https://github.com/user-attachments/assets/f6bb59af-cae4-4e66-9f70-6f184e70d75d" />

<img width="1710" height="692" alt="image" src="https://github.com/user-attachments/assets/eb4a33f1-dbbb-44b0-a00c-722e978f2545" />

<img width="1917" height="627" alt="image" src="https://github.com/user-attachments/assets/3e3b7363-bf2d-492e-ae19-3a3c6e94e762" />
if we create web-server we will keep it in private subnet here as an example i have created jump-server as an ex. only so I chose public subnet
we can also attach load balancer. as of now I left it

<img width="1865" height="630" alt="image" src="https://github.com/user-attachments/assets/1c426af7-f032-407c-9a43-44ce43f5385a" />

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/32d1426d-67f2-4732-a20e-d507243ca2e5" />

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/93295bd1-b565-497a-b966-1dbef4f158d0" />

<img width="1627" height="762" alt="image" src="https://github.com/user-attachments/assets/a249a7c6-c45a-41a9-a23b-1b68366e8f03" />


## Step 4: Create an Auto Scaling Configuration (Metric-Based)

This configuration defines when the Instance Pool should automatically scale out (add instances) or scale in (remove instances).

1. Navigate to **Compute > Auto Scaling Configurations**.
2. Click **Create Auto Scaling Configuration**.
3. Under **General Information**:
   - **Name:** Enter a name (e.g., `web-app-autoscaling`).
   - **Resource:** Select **Instance Pool** and choose the Instance Pool created in Step 3.
4. Under **Auto Scaling Policy**:
   - **Policy Type:** Select **Metric-based Auto Scaling**.
5. Configure the **Metric and Scaling Rules**:
   - Autoscaling policy name- cpu-autoscaling-policy
   - Cooldown in seconds- 300 leave it default
   - **Metric Type:** Select **CPU Utilization** (or **Memory Utilization**, if available).
   - **Instance Pool Performance Bounds (Limits):**
     - **Minimum Number of Instances:** `1`
     - **Maximum Number of Instances:** `5` (the maximum limit you want to allow)
     - **Initial Number of Instances:** `1`
   - **Scale-Out Rule (Add Instances):**
     - **Threshold:** Set the target metric threshold (e.g., Greater than `70%` CPU utilization).
     - **Scaling Action:** Add `1` instance (or more, based on your requirement).
     - **Cooldown Period:** `300` seconds (5 minutes is a common default).
   - **Scale-In Rule (Remove Instances):**
     - **Threshold:** Set a lower threshold (e.g., Less than `20%` CPU utilization).
     - **Scaling Action:** Remove `1` instance.
6. Click **Create Auto Scaling Configuration**.

<img width="1919" height="681" alt="image" src="https://github.com/user-attachments/assets/62f378af-54ad-455a-903a-2086fb0fa39f" />

<img width="1917" height="687" alt="image" src="https://github.com/user-attachments/assets/ff99b5fb-052c-4390-b816-a3646ec5ab34" />

<img width="1917" height="725" alt="image" src="https://github.com/user-attachments/assets/cd0e6c08-79b3-4f38-a4c2-7e5f03fa0db5" />

<img width="1917" height="656" alt="image" src="https://github.com/user-attachments/assets/5580d197-e8f6-43e8-835e-320d28706713" />

<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/7a24385e-95fb-471a-b4c6-06fb1d456d5b" />

<img width="1607" height="712" alt="image" src="https://github.com/user-attachments/assets/39e9dd25-099d-4911-8bf1-27ea6ff88bb4" />

Note:- Initially 3 instances were running jump-server-1,2,3 and manually I have deleted 3 instances but in a minute only 3 instances i.e jump-server-4,5,6 automatically created and running because I have opted initial instances should be 3

In modern cloud environments, Horizontal Scaling is generally preferred over Vertical Scaling because it provides better availability, scalability, and fault tolerance.

In Vertical Scaling, we increase the resources of an existing server, such as CPU or memory. In many cases, changing the shape or resizing the instance requires a reboot or maintenance activity. During that period, the application may experience downtime or reduced availability.

For example, during peak business events such as a festival sale, even a few minutes of downtime can result in significant revenue loss and a poor customer experience.

In Horizontal Scaling, instead of modifying an existing server, we add additional servers to the environment. Existing instances continue serving traffic while new instances are launched and added behind a Load Balancer. This minimizes downtime and provides better availability.

Horizontal Scaling also offers better fault tolerance because if one instance fails, traffic can be routed to the remaining healthy instances.










