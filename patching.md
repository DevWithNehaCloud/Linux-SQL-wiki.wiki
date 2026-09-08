
create dynamic group



<img width="1917" height="606" alt="image" src="https://github.com/user-attachments/assets/d55698a0-d8e3-455f-8bc5-5ba5eb1fea61" />

<img width="1916" height="690" alt="image" src="https://github.com/user-attachments/assets/77384d98-16ab-4b77-8119-7a8ebbede43d" />

give the compartment OCID(in which your VM's are) and click on create

create policy

<img width="1917" height="546" alt="image" src="https://github.com/user-attachments/assets/71e05b7b-2df2-4432-a187-e7dcac7df4ce" />

<img width="1661" height="557" alt="image" src="https://github.com/user-attachments/assets/17e62422-8a57-40bd-9141-43c5cc4ad46e" />

first create profile

<img width="1924" height="762" alt="image" src="https://github.com/user-attachments/assets/8adcc26d-f436-443d-aeef-c92b7cb2da6b" />

<img width="1457" height="637" alt="image" src="https://github.com/user-attachments/assets/59fe55e0-4901-4814-8327-cc75af6a74ac" />

<img width="1917" height="637" alt="image" src="https://github.com/user-attachments/assets/73a5fb60-7740-4206-a7db-72151c4c52ab" />

<img width="1537" height="710" alt="image" src="https://github.com/user-attachments/assets/12dcd238-ab44-4385-9276-4aaa6979a4a8" />


Step 4: Enable Oracle Cloud Agent Plugins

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

Run Now or Schedule Later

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


