### Security List vs NSG

**Security Lists** work at the **subnet level**, so their rules apply to all VMs in that subnet.

**NSGs (Network Security Groups)** work at the **individual VM/VNIC level**, allowing you to create different network rules for specific VMs without creating separate subnets.

### Example

Suppose you have three VMs in the same subnet:

- Web Server
- Application Server
- Database Server

The subnet's Security List allows:
- SSH (Port 22)
- HTTP (Port 80)

Since the Security List is applied at the subnet level, all three VMs inherit these rules.

Now, you want only the Web Server to accept HTTP traffic.

You can create an NSG called **Web-NSG** and allow Port 80 in that NSG, then attach it only to the Web Server. Remove the port 80 from the security list of subnet

This way:
- Web Server → HTTP (Port 80) allowed
- Application Server → HTTP not required
- Database Server → HTTP not required

Without NSGs, you might need separate subnets to achieve this level of control. NSGs provide fine-grained security at the VM level while keeping all VMs in the same subnet.

### NOTE:- If Port 80 is allowed in the Security List, all instances in that subnet can receive Port 80 traffic, regardless of their NSG configuration. To allow Port 80 only for the Web Server, I would remove Port 80 from the Security List and allow it only through an NSG attached to the Web Server. This provides instance-level security control.

### Interview Note

Think of a Security List as a **building security policy** that applies to everyone in the building, while an NSG is a **personal access card** that gives specific permissions to individual rooms or users.

---

## 📊 Core Differences (Comparison Table)

| Technical Feature | Security Lists (SL) | Network Security Groups (NSG) |
| :--- | :--- | :--- |
| **Scope / Level** | **Subnet Level** (Applies to all VNICs inside the subnet) | **VNIC / Instance Level** (Applies only to attached VNICs) |
| **Granularity** | Coarse-grained (Broad subnet policy enforcement) | Fine-grained (Micro-segmentation / Application specific) |
| **Association** | Associated directly with a Subnet (1 Subnet = up to 5 SLs) | Attached directly to VNICs (1 VNIC = up to 5 NSGs) |
| **Rule Limits** | Max 300 rules per Security List | Max 120 rules per NSG |
| **Source/Destination Types**| CIDR blocks, Service CIDRs | CIDR blocks, Service CIDRs, **or another NSG ID** |
| **Primary Architectural Role** | Baseline security guardrails | Application-centric access control & micro-segmentation |

---

## 🔍 Deep-Dive Technical Explanation

### 1. Security Lists (Subnet-Level Firewall)
* Security Lists apply to the entire Subnet. Every Virtual Network Interface Card (VNIC) or Compute Instance launched within that subnet automatically inherits all rules defined in its attached Security Lists.
* **Best Used For:** Enforcing common baseline rules across all resources in a network tier (e.g., allowing default SSH/RDP access across management subnets).
* **Limitations:** If different VMs in the same subnet require distinct security rules, using Security Lists forces architects to split resources across multiple subnets, leading to subnet sprawl.

### 2. Network Security Groups (NSG) (VNIC-Level Firewall)
* Network Security Groups apply rules directly to targeted VNICs, regardless of which subnet they belong to.
* **Best Used For:** Workload-specific isolation and multi-tier application architectures (e.g., isolating Web, Application, and Database tiers within a single flat network).
* **Key Feature (NSG Referencing):** Unlike Security Lists, NSG rules allow using **another NSG ID** as the source or destination. This enables dynamic grouping without hardcoding specific CIDR blocks or IP addresses.

---

## ⚙️ Traffic Evaluation Logic (How OCI Processes Rules)

When incoming traffic reaches an OCI Compute Instance:

1. **Union Logic (OR Condition):** OCI evaluates rules across **both** the attached Security Lists (Subnet Level) and Network Security Groups (VNIC Level) simultaneously.
2. **Permissive Evaluation:** If **EITHER** a Security List **OR** an NSG allows the traffic port, the connection is **ALLOWED**.
3. **Implicit Deny:** OCI security firewalls use an explicit *Allow-List* model. There are no explicit "Deny" rules. Any traffic not explicitly allowed by either construct is silently dropped.

---

## 🎯 Key Interview Talking Points (Q&A Format)

**Q1: What is the main difference between Security Lists and NSGs in OCI?**
> *"Security Lists work at the subnet level, so their rules apply to all VMs inside that subnet. NSGs (Network Security Groups) work at the individual VM/VNIC level, allowing you to control network access for specific VMs without creating separate subnets.

or

A Security List applies the same network rules to every VM in a subnet. An NSG allows you to create different network rules for individual VMs, giving you more flexibility and better control over traffic.

"*

**Q2: What happens if Port 80 is removed from the Subnet's Security List, but allowed in the instance's NSG?**
> *"The web server will still be accessible on Port 80. OCI evaluates Security Lists and NSGs using an **OR (Union)** condition—if traffic is allowed in either location, it passes through successfully."*

**Q3: Why recommends Oracle using NSGs over Security Lists for complex applications?**
> *"NSGs separate network topology from security topology. They allow resources belonging to different application tiers (like Web and DB) to reside in the same subnet while maintaining strict security separation at the VNIC level."*



## STEPS

1. create vm in public subnet

<img width="1597" height="491" alt="image" src="https://github.com/user-attachments/assets/abe41e93-d359-43b4-95b1-ec74ad1dc2b2" />

2. run these commands in putty

Allow Port 80 in the Linux OS Firewall (firewalld)
~~~
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
~~~

~~~
sudo firewall-cmd --reload
~~~

<img width="1132" height="250" alt="image" src="https://github.com/user-attachments/assets/5429e298-b695-48c3-a4e0-dd2f9ab238bd" />

Now, start a simple Python web server on the VM for testing purposes.

~~~
sudo python3 -m http.server 80
~~~

The command python3 -m http.server 80 starts a lightweight temporary web server using Python. It does not install Apache or Nginx. We use it only for testing purposes to verify that traffic can reach Port 80. If the browser successfully opens the page, it confirms that the network path, NSG, firewall, and port configuration are working correctly.

Even if the NSG and other network configurations are correct, the connection will fail if no application is listening on Port 80. Instead of installing a full web server such as Apache or Nginx just for testing, we use this Python command to quickly start a temporary service that listens on Port 80 and responds to browser requests. This helps us verify connectivity with minimal setup.

(This command will keep the terminal session busy because the web server runs in the foreground. Leave it running while you perform the test.)

<img width="732" height="110" alt="image" src="https://github.com/user-attachments/assets/8e6d6608-5d1f-48cf-9f5a-33e150dd6c73" />

and in browser type

http://<YOUR_VM_PUBLIC_IP>

<img width="1821" height="837" alt="image" src="https://github.com/user-attachments/assets/87fa3738-873a-4942-bf80-3fdb474dd1bd" />

# Demonstrating How Port 80 Works Through an NSG Even When It Is Closed in the Security List

In this lab, we will prove that Port 80 can still be accessed through a Network Security Group (NSG) even when Port 80 is not allowed in the Security List.

## Step 1: Create an NSG

1. Navigate to **OCI Console → VCN → your VCN.
2. select Security tab
3. Scroll down for Network Security Groups
2. Click **Create Network Security Group**.
3. Enter the name **Web-NSG** and click **Next**.

<img width="1917" height="821" alt="image" src="https://github.com/user-attachments/assets/a4454490-72cd-4e60-9ff6-3502e72c4b62" />




## Step 2: Add an Ingress Rule

Configure the following rule:

| Parameter | Value |
|------------|---------|
| Source Type | CIDR |
| Source CIDR | 0.0.0.0/0 |
| IP Protocol | TCP |
| Destination Port Range | 80 |

4. Click **Create**.

<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/62490dbe-9e84-4caf-8a43-2179298c773d" />

<img width="1592" height="540" alt="image" src="https://github.com/user-attachments/assets/0dd4e830-bff4-483b-a0a1-81521154ae65" />

## Step 3: Attach the NSG to the VM

1. Navigate to **Compute → Instances**.
2. Open your **Test-Web-VM** instance.
3. click on Networking tab
4. after NSG option click on Edit
5. Select **Web-NSG** from the list.
7. Click **Save Changes**.

<img width="1597" height="792" alt="image" src="https://github.com/user-attachments/assets/c8dbb5de-0a29-4648-b8ba-6a15bc58a6b8" />

<img width="1532" height="756" alt="image" src="https://github.com/user-attachments/assets/8b67d2f2-a27e-48b9-b422-2f821a317f9f" />

## Step 4: Verify Access

1. Open a web browser.
2. Access the VM using its **Public IP Address**.
3. Refresh the page.

### Result

The web page opens successfully.

<img width="637" height="462" alt="image" src="https://github.com/user-attachments/assets/42d02bae-8037-49be-af69-0f88f4a8a57b" />


## Conclusion

Even though Port 80 is not allowed in the subnet's Security List, the NSG attached to the VM allows the traffic, and the web page becomes accessible.

### Interview / Wiki Note

In OCI, **Security Lists and Network Security Groups (NSGs) work using an OR condition (Union Model).**

This means:

- If traffic is allowed by the **Security List**, it is permitted.
- If traffic is allowed by the **NSG**, it is permitted.
- Traffic is blocked only when **both Security List and NSG deny it**.

Therefore, if Port 80 is allowed in either the Security List or the NSG, the traffic will be allowed to reach the VM.

In OCI, Security Lists and NSGs follow a union model. Traffic is allowed if it is permitted by either the Security List or the NSG. Therefore, even if a port is not open in the Security List, the traffic can still reach the instance if the NSG allows it.

## Production Best Practice

In production environments, **Security Lists are typically kept minimal** (or nearly empty), and most network access rules are managed through **Network Security Groups (NSGs)**.

### Example

- **Web Server NSG** → Allow Ports **80 (HTTP)** and **443 (HTTPS)**
- **Application Server NSG** → Allow Port **8080**
- **Database Server NSG** → Allow Port **1521** only from the **Application Server NSG**

This approach allows different security rules to be applied to individual servers within the same subnet, providing better security, flexibility, and micro-segmentation without creating multiple subnets.

### Benefits

- Granular VM-level security control
- Better network segmentation
- Easier rule management
- Reduced exposure of unnecessary ports
- No need to create multiple subnets for different server roles

### Interview Note

> In production environments, Security Lists are usually kept minimal, while NSGs are used for fine-grained access control. For example, a Web Server NSG can allow Ports 80 and 443, an Application Server NSG can allow Port 8080, and a Database Server NSG can allow Port 1521 only from the Application Server. This provides VM-level security and micro-segmentation within the same subnet.