1. Create private instance in private subnet in my ex. I have created in hub_network_compartment

<img width="1605" height="612" alt="image" src="https://github.com/user-attachments/assets/ea5f7f81-897e-4a64-a838-139d2125ce59" />

2. select your vcn then click on tab subnet click on private subnet click on security tab and click on hub-private-security-list

<img width="1592" height="732" alt="image" src="https://github.com/user-attachments/assets/dab8b434-3ac1-40da-9f42-1c242bb7679b" />

click on security rules and add ingress and outgress rule

for port 22 give the cidr of your VCN

<img width="1657" height="783" alt="image" src="https://github.com/user-attachments/assets/e2e6fde5-78dc-4b7e-aa8e-d2bdf39f52c8" />


3. Create bastion service Identity&Security-click on -Bastion

<img width="1906" height="772" alt="image" src="https://github.com/user-attachments/assets/92cb3e5b-cd15-4647-a95f-e466675c945d" />

<img width="1592" height="450" alt="image" src="https://github.com/user-attachments/assets/901e0b09-0057-4c7f-81c1-8fb53efa9113" />

select your vcn and private subnet and in cidr block allowlist add 0.0.0.0/0 no other things need to enable. click on create bastion

<img width="1915" height="757" alt="image" src="https://github.com/user-attachments/assets/8d90809f-7945-48cc-afff-a4adb24f1a32" />

<img width="1602" height="605" alt="image" src="https://github.com/user-attachments/assets/8e49b2fd-4998-468a-a3ef-456252be957f" />

