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


Option 3: Professional & Concise

Conclusion

Successfully validated policy-based access control:

With IAM Policy: Granted Object Storage access. ✅

Without IAM Policy: Denied Object Storage access. ❌