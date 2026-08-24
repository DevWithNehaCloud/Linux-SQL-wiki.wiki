# OCI Dynamic Groups and Instance Principals – Accessing Object Storage from a Compute Instance

## Overview

In Oracle Cloud Infrastructure (OCI), **Dynamic Groups** and **Instance Principals** enable OCI resources such as Compute Instances to securely access other OCI services without storing user credentials or API keys on the instance.

This approach follows the principle of secure machine-to-machine authentication and authorization.

---

# What is a Dynamic Group?

A **Dynamic Group** is a collection of OCI resources (such as Compute Instances) that are treated as a group for authorization purposes.

Unlike a User Group, which contains human users, a Dynamic Group contains OCI resources.

## User Group vs Dynamic Group

| User Group | Dynamic Group |
|------------|---------------|
| Contains human users | Contains OCI resources |
| Used for user access management | Used for resource access management |
| Users authenticate with credentials | Resources authenticate using Instance Principals |
| Permissions granted through IAM Policies | Permissions granted through IAM Policies |

### Example

```text
User
   ↓
User Group
   ↓
IAM Policy
   ↓
OCI Resources
```

```text
Compute Instance
        ↓
Dynamic Group
        ↓
IAM Policy
        ↓
OCI Services
```

---

# What is an Instance Principal?

An **Instance Principal** is an authentication mechanism that allows a Compute Instance to securely authenticate to OCI services without using user credentials or API keys.

Using Instance Principals eliminates the need to store sensitive credentials on the server.

## Interview Definition

> A Dynamic Group is used to group OCI resources such as Compute Instances, and Instance Principal allows those instances to authenticate to OCI services without using user credentials or API keys. IAM policies then determine which OCI resources these instances can access and what actions they are permitted to perform.

---

# Practical Objective

The objective of this practical was to allow a Compute Instance to access an Object Storage Bucket using:

- Dynamic Group
- Instance Principal
- IAM Policy

without configuring any OCI user credentials or API keys on the server.

---

# Architecture

```text
Compute Instance
        ↓
Instance Principal
        ↓
Dynamic Group
        ↓
IAM Policy
        ↓
Object Storage Bucket
```

---

# Environment Used

## Compute Instance

```text
instance-test-dynamic-group
```

## Object Storage Bucket

```text
test-bucket-dynamic-group
```

## Test File

```text
test-dynamic-group.txt
```

---

# Step 1 – Create an Object Storage Bucket

Navigate to:

```text
Storage
   ↓
Object Storage & Archive Storage
   ↓
Buckets
```

Create a bucket:

```text
test-bucket-dynamic-group
```

Upload a test file:

```text
test-dynamic-group.txt
```

---

# Step 2 – Create a Compute Instance

Create or use an existing Linux Compute Instance.

```text
instance-test-dynamic-group
```

This instance will be used to access Object Storage.

---

# Step 3 – Create a Dynamic Group

Navigate to:

```text
Identity & Security
      ↓
Domains
      ↓
Dynamic Groups
```

Create a Dynamic Group.

Example:

```text
DG-ObjectStorage-Test
```

## Matching Rule

Add the Compute Instance to the Dynamic Group using its OCID.

Example:

```text
instance.id = '<INSTANCE_OCID>'
```

This ensures that the specified Compute Instance becomes a member of the Dynamic Group.

---

# Step 4 – Create an IAM Policy

Navigate to:

```text
Identity & Security
      ↓
Policies
```

Create a policy that grants Object Storage access to the Dynamic Group.

## Policy Statement

```text
Allow dynamic-group DG-ObjectStorage-Test to read objects in compartment <Compartment-Name>
```

This policy allows instances in the Dynamic Group to read Object Storage objects.

---

# Step 5 – Install OCI CLI

Connect to the Compute Instance using SSH.

Install OCI CLI:

```bash
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"
```

Verify installation:

```bash
oci --version
```

Successful output confirms OCI CLI installation.

---

# Step 6 – Verify Instance Principal Authentication

Run:

```bash
oci os ns get --auth instance_principal
```

## Result

The Object Storage namespace was returned successfully.

Example:

```text
{
  "data": "namespace-name"
}
```

This confirms that Instance Principal authentication is working correctly.

---

# Step 7 – Access Object Storage Using Instance Principal

Run:

```bash
oci os object list \
--bucket-name test-bucket-dynamic-group \
--auth instance_principal
```

## Result

```text
{
  "data": [
    {
      "name": "test-dynamic-group.txt"
    }
  ]
}
```

The object stored inside the bucket was successfully listed.

## Validation Flow

```text
Compute Instance
        ↓
Instance Principal
        ↓
Dynamic Group
        ↓
IAM Policy
        ↓
Object Storage Bucket
        ↓
test-dynamic-group.txt
        ↓
Access Allowed ✅
```

This confirms that the Compute Instance successfully accessed Object Storage using Dynamic Group permissions.

---

# Step 8 – Test Access Denied Scenario

To verify that access was being granted through the IAM Policy, the policy was temporarily removed.

## Action

Delete the IAM Policy:

```text
DG-ObjectStorage-Policy
```

Wait a few minutes for policy changes to propagate.

Run the same command again:

```bash
oci os object list \
--bucket-name test-bucket-dynamic-group \
--auth instance_principal
```

## Result

```text
BucketNotFound
```

Error message:

```text
Either the bucket does not exist or you are not authorized to access it.
```

## Validation Flow

```text
Compute Instance
        ↓
Instance Principal
        ↓
Dynamic Group
        ↓
IAM Policy Removed ❌
        ↓
Object Storage Bucket
        ↓
Access Denied ❌
```

This confirmed that Object Storage access was dependent on the IAM Policy.

---

# Step 9 – Restore the IAM Policy

Recreate the IAM Policy:

```text
Allow dynamic-group DG-ObjectStorage-Test to read objects in compartment <Compartment-Name>
```

After policy propagation, access to Object Storage is restored.

---

# Key Learnings

- Dynamic Groups are used to group OCI resources such as Compute Instances.
- Dynamic Groups do not contain human users.
- Instance Principals allow Compute Instances to authenticate to OCI services without storing credentials.
- IAM Policies define what actions a Dynamic Group can perform.
- Object Storage access can be securely granted to Compute Instances using Dynamic Groups and Instance Principals.
- No API Keys or User Credentials are required on the server.
- Removing the IAM Policy immediately impacts resource access.
- This provides a secure and scalable approach for machine-to-machine authentication in OCI.

---

# Summary

In this practical, we configured a Compute Instance to access an Object Storage Bucket using Dynamic Groups and Instance Principals.

A Dynamic Group was created and the Compute Instance was added using a matching rule based on the instance OCID. An IAM Policy was then created to grant Object Storage permissions to the Dynamic Group.

Using Instance Principal authentication, the Compute Instance successfully accessed the Object Storage Bucket and listed the uploaded object. To validate the authorization flow, the IAM Policy was temporarily removed, which resulted in access being denied. Once the policy was restored, access was re-established.

This practical demonstrates how OCI Dynamic Groups, Instance Principals, and IAM Policies work together to provide secure resource-to-resource authentication and authorization without requiring user credentials or API keys.



## STEPS

<img width="1931" height="733" alt="image" src="https://github.com/user-attachments/assets/bdba307f-fe54-4084-9029-9798c99fca44" />

Matching rules determine which Compute instances are included in this Dynamic Group. You can add a specific instance by referencing its OCID:

<img width="1918" height="712" alt="image" src="https://github.com/user-attachments/assets/29f5963d-fc86-41ea-92e7-ecc431d338b6" />

<img width="1913" height="687" alt="image" src="https://github.com/user-attachments/assets/068d8236-058b-4d98-8db5-8e84d0adfe2e" />

<img width="1918" height="667" alt="image" src="https://github.com/user-attachments/assets/37aa4694-cac4-40cc-b398-2ce91dd03470" />

dynamic group has been created

<img width="1627" height="407" alt="image" src="https://github.com/user-attachments/assets/43a2ea12-1db0-48e1-bfe4-d6b4795366eb" />

<img width="1632" height="676" alt="image" src="https://github.com/user-attachments/assets/09204cf0-a563-4b44-ba0f-fb5b500f1cbe" />

Now on the left panel click on policy and click on create policy

Granting object read permissions to the dynamic group for testing:

<img width="1916" height="682" alt="image" src="https://github.com/user-attachments/assets/984f414a-2292-4680-9071-821590508fb2" />

Grants read access on Object Storage objects in the target compartment to all Compute instances belonging to this Dynamic Group.

<img width="1627" height="523" alt="image" src="https://github.com/user-attachments/assets/32c8133a-7bca-4bba-8578-df94dcba7750" />

Test Instance Principal Authentication via OCI CLI

Connect to your Compute Instance via SSH and verify that the OCI CLI is installed:

if not install oci cli

~~~
oci --version
~~~

Step 1: Test OCI Authentication Using Instance Principal

Run the following command on your Compute Instance to verify authentication:

then

~~~
oci os ns get --auth instance_principal
~~~

If the Dynamic Group and Instance Principal setup is configured correctly, the command returns your Object Storage namespace:

<img width="1027" height="167" alt="image" src="https://github.com/user-attachments/assets/9f9b356f-e8d5-4f6c-85ea-d3b2c56c77e2" />


Step 2: Verify Object Read Access

Execute this command from inside your Compute Instance to confirm you can view the bucket contents:

~~~
oci os object list --bucket-name <YOUR_BUCKET_NAME> --auth instance_principal
~~~


<img width="1546" height="371" alt="image" src="https://github.com/user-attachments/assets/dfa9fd2e-837c-4a9d-822d-76207fcf3064" />

Verification Success

Seeing "name": "test-dynamic-group.txt" in the response verifies that your Dynamic Group has successfully authenticated via Instance Principal and has read access to the bucket. ✅

Option 2: Clear & Step-by-Step

You can download the object locally to verify its content using this command:

~~~
oci os object get \
--bucket-name test-bucket-dynamic-group \
--name test-dynamic-group.txt \
--file downloaded.txt \
--auth instance_principal
~~~

~~~
cat downloaded.txt
~~~

<img width="722" height="173" alt="image" src="https://github.com/user-attachments/assets/40323e53-819a-427f-9c9d-c0fed71e7c16" />


after deleting the policy getting the below error

<img width="1915" height="371" alt="image" src="https://github.com/user-attachments/assets/90ba519e-271e-4208-92bf-c24980f983b6" />


```
Compute Instance
       ↓
Instance Principal
       ↓
Dynamic Group
       ↓
IAM Policy ❌ Removed
       ↓
Object Storage
       ↓
Access Denied ❌
```

Option 3: Professional & Concise

Conclusion

Successfully validated policy-based access control:

With IAM Policy: Granted Object Storage access. ✅

Without IAM Policy: Denied Object Storage access. ❌