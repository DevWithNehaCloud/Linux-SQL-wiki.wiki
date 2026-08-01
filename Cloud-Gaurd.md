search in oci console Cloud Guard and enable it

<img width="1916" height="717" alt="image" src="https://github.com/user-attachments/assets/3affab53-f310-4abf-a7c9-c498c8035866" />

<img width="1917" height="645" alt="image" src="https://github.com/user-attachments/assets/3384b9a4-e5e2-474d-a180-5e7fd117ec7f" />

Now click on next

<img width="1912" height="757" alt="image" src="https://github.com/user-attachments/assets/9488bb24-d1b3-4104-a6c5-63df6afc964f" />

<img width="1917" height="761" alt="image" src="https://github.com/user-attachments/assets/33adc515-aa2f-440b-9b12-dc506db1a859" />

Now Cloud Guaurd has been enabled

<img width="1917" height="542" alt="image" src="https://github.com/user-attachments/assets/bb7a8f13-bed5-477b-b3fd-a52d4b7fed92" />


## 2. Create a Security Zone Compartment (Establish a Strict Security Boundary)

1. Navigate to **Identity & Security → Security Zones** in the OCI Console.
2. Click **Create Security Zone**.
3. Enter a name for the Security Zone (for example: **My_Secure_Compartment**).
4. Select a **Security Zone Recipe**. This automatically applies security policies and guardrails to ensure resources comply with OCI security best practices, such as preventing data from being exposed publicly.
5. Choose or create the compartment that will be protected by the Security Zone.
6. Click **Create** to create the Security Zone Compartment.

Once created, all resources within this compartment must comply with the Security Zone policies, providing a strong security boundary for sensitive workloads and data.


<img width="1906" height="767" alt="image" src="https://github.com/user-attachments/assets/86eab05f-90af-460c-8faf-6d735acd6a0e" />






