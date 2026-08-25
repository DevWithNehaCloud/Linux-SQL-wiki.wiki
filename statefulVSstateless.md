## stateful connection in security rule 

only in ingress rule tcp 22 0.0.0.0/0

without any egress rule not even 0.0.0.0/0   NO egress rule

stateless   **NO**

putty ssh connected

------------------------------------------------------------------------------------------------------------------------------------

## stateless connection in security rule 

without any egress rule not even 0.0.0.0/0  

only in ingress rule tcp 22 0.0.0.0/0

stateless   **YES**



### putty SSH not connected connection time out error


Your Laptop
    │
    │ SSH Request
    │ TCP/22
    ▼
   OCI VM
    │
    │ ❌ Response blocked
    ▼
Your Laptop


now adding egress rule

0.0.0.0/0 all protocol

<img width="1612" height="327" alt="image" src="https://github.com/user-attachments/assets/ec9af5f8-c4d1-4b25-ac5a-56207c5603f5" />

now will try to connect putty SSh again

now putty ssh connected.


# OCI Stateful vs Stateless Security Rules

## Overview

In OCI, **Stateful** and **Stateless** rules are used with **Security Lists** and **Network Security Groups (NSGs)** to control network traffic.

The main difference is how **return traffic** is handled.

---

## Stateful Rules

A **Stateful rule** tracks the connection state and automatically allows the corresponding return traffic when the initial request is permitted.

### Example

If SSH traffic is allowed:

```text
Source: 0.0.0.0/0
Protocol: TCP
Destination Port: 22
Stateless: Unchecked
```

The SSH request is allowed, and the response traffic is automatically permitted.

### Benefits

- Easier to configure and manage
- Fewer rules are required
- Return traffic is automatically allowed
- Suitable for most application workloads

---

## Stateless Rules

A **Stateless rule** does not track connection state. Therefore, traffic in both directions must be explicitly controlled using **Ingress and Egress rules**.

### Example

If SSH Ingress is allowed:

```text
Source: 0.0.0.0/0
Protocol: TCP
Destination Port: 22
Stateless: Checked
```

An appropriate Egress rule is also required for the response traffic.

### Benefits

- Provides explicit control over traffic in both directions
- Useful for specialized networking and security requirements
- Can be used with network appliances and specific security architectures

---

## Stateful vs Stateless

| Feature | Stateful | Stateless |
|---|---|---|
| Connection tracking | Yes | No |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Egress rule for return traffic | Usually not required | Required |
| Configuration | Simpler | More explicit |
| Common usage | General application workloads | Specialized networking/security |

---

# OCI Practical Test

We tested the difference between Stateful and Stateless rules using an **OCI Public VM and PuTTY SSH connection**.

## Step 1: Stateful Test

The SSH Ingress rule was configured as:

```text
Source: 0.0.0.0/0
Protocol: TCP
Destination Port: 22
Stateless: Unchecked
```

The default Egress rule:

```text
Destination: 0.0.0.0/0
Protocol: All
```

was removed temporarily.

A new PuTTY SSH connection was tested.

### Result

**SSH connection was successful.**

This demonstrated that the **Stateful rule automatically allowed the return traffic**, even without an explicit Egress rule.

---

## Step 2: Stateless Test

The same SSH Ingress rule was changed to:

```text
Source: 0.0.0.0/0
Protocol: TCP
Destination Port: 22
Stateless: Checked
```

No Egress rule was configured.

A new PuTTY SSH connection was attempted.

### Result

```text
Network Error: Connection timed out
```

This demonstrated that the return traffic was **not automatically allowed** with a Stateless rule.

---

## Step 3: Add Egress Rule

An Egress rule was then added:

```text
Destination: 0.0.0.0/0
Protocol: All
Stateless: Checked
```

After saving the rule, a new PuTTY SSH connection was tested.

### Result

**SSH connection was successful.**

This confirmed that with a **Stateless rule, return traffic must be explicitly permitted through an Egress rule.**

---

## Traffic Flow

### Stateful

```text
Laptop
   |
   | SSH Request - TCP/22
   v
 OCI VM
   |
   | Return Traffic
   | Automatically Allowed
   v
Laptop
```

### Stateless

```text
Laptop
   |
   | SSH Request - TCP/22
   v
 OCI VM
   |
   | Return Traffic
   | Not Automatically Allowed
   v
Laptop
   |
   X
Connection Timeout
```

After adding the required Egress rule:

```text
Laptop
   |
   | SSH Request
   v
 OCI VM
   |
   | Explicit Egress Rule
   | Return Traffic Allowed
   v
Laptop
   |
   ✓
SSH Connection Successful
```

---

# Key Takeaway

> **Stateful rules track the connection state and automatically allow the corresponding return traffic, making them easier to configure and manage. Stateless rules do not track connection state, so traffic in both directions must be explicitly allowed through Ingress and Egress rules.**


