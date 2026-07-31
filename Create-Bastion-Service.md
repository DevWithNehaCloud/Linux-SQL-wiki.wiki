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

4. Create Bastion session

click on your bastion service

<img width="1580" height="610" alt="image" src="https://github.com/user-attachments/assets/6825bc3f-bee0-409a-a8bc-c221169e5693" />

go to session tab click on create session

<img width="1595" height="687" alt="image" src="https://github.com/user-attachments/assets/ca0d6d7d-0ddf-4b51-aa4a-9c72a040e6f9" />

Session Type: SSH Port Forwarding Session

Session Name: putty-session

Connect to Target Host Using: IP Address

IP Address: Private IP of your Private VM (ex. 10.0.1.x)

Port: 22

Add SSH Key: upload Public Key (.pub file) upload or paste I have uploaded

then click on Create Session

<img width="1912" height="625" alt="image" src="https://github.com/user-attachments/assets/76a79e7c-4063-402a-be9a-40c28d042f4d" />

<img width="1912" height="362" alt="image" src="https://github.com/user-attachments/assets/6c2ea7e4-7a5f-44fc-9fdb-e2480a0ffcfa" />

Now Session has been created, copy the SSH command

<img width="1602" height="742" alt="image" src="https://github.com/user-attachments/assets/db4b5f05-3d34-4032-841d-ccda0dffa88b" />

5. Now open putty in your system

1. Session Tab (Host Name और Port):
PuTTY खोलते ही सबसे पहला पेज Session का दिखेगा।

Host Name (or IP address): यहाँ अपनी कॉपी की हुई कमांड में से ocid1.bastion-session... वाला पूरा लम्बा एड्रेस (बिना quotes के) डालें।

Port: 22 रहने दें।

2. Auth Tab (Private Key .ppk अटैच करें):
बाएँ साइड मेन्यू में जाएं: Connection > SSH > Auth > Credentials।

Private key file for authentication के सामने Browse बटन पर क्लिक करें।

अपनी डाउनलोड की हुई .ppk फ़ाइल सिलेक्ट करें।

3. Tunnels Tab (Port Forwarding सेट करें):
बाएँ साइड मेन्यू में जाएं: Connection > SSH > Tunnels।

Source port: यहाँ टाइप करें 2222 (यह आपका लोकल पोर्ट होगा)।

Destination: यहाँ अपने Private VM की IP और Port डालें, जैसे: 10.0.1.x:22 (अपनी VM की असली Private IP डालें)।

Add बटन पर क्लिक करें। आपको ऊपर डिब्बे में L2222 10.0.1.x:22 लिखा हुआ दिखने लगेगा।

4. Connect (Open):
वापस सबसे ऊपर Session वाले टैब पर आएँ।

Saved Sessions में नाम दें: oci-bastion-tunnel और Save पर क्लिक कर दें (ताकि अगली बार आपको यह सब दोबारा टाइप न करना पड़े)।

अब नीचे Open पर क्लिक करें!

जैसे ही आप Open करेंगी, एक काली टर्मिनल विंडो खुलेगी। उसे खुला रहने दें (उसे बंद मत करिएगा, वही आपकी टनल है)।

यह करने के बाद मुझे बताइए, फिर हम बस एक क्लिक में अपने Private Instance के अंदर पहुँच जाएँगे!

<img width="592" height="536" alt="image" src="https://github.com/user-attachments/assets/9329836f-23ae-4957-b395-1ff3b00dba7d" />

<img width="592" height="540" alt="image" src="https://github.com/user-attachments/assets/b2d2e4fb-f0c3-4ef6-a4aa-183d7014216d" />

after click on add button it will look like 

<img width="597" height="532" alt="image" src="https://github.com/user-attachments/assets/ce20fb51-a0d7-4c58-b3da-48e9f0e9807c" />

click on save

<img width="599" height="537" alt="image" src="https://github.com/user-attachments/assets/61690267-f136-4b40-ae49-e4df9d7818ea" />

Now click on open 

<img width="602" height="538" alt="image" src="https://github.com/user-attachments/assets/bdea52a7-ca98-48a5-88d2-89cbe95230d0" />

click on Accept

<img width="827" height="590" alt="image" src="https://github.com/user-attachments/assets/2f4f1b3b-d8a4-435d-bd26-2583deffa877" />

this error will come

<img width="1066" height="517" alt="image" src="https://github.com/user-attachments/assets/c18f6934-1ba2-4d2c-b31d-b7a783db1839" />

यह एरर आना बिल्कुल नॉर्मल है, घबराइए मत! इसका मतलब है कि Bastion सर्विस ने सफलतापूर्वक कनेक्ट कर लिया है, लेकिन वो आपको direct shell (कमांड प्रॉम्प्ट) नहीं खोलने दे रही क्योंकि हमने Port Forwarding Session बनाया है।

OCI Bastion सिर्फ एक टनल (Bridge) की तरह काम करता है, इसलिए यह "direct-tcpip" ही स्वीकार करता है।

इसे सही करने के लिए PuTTY में सिर्फ 1 छोटा सा सेटिंग्स चेंज करना है:
PuTTY का Fatal Error वाला पॉप-अप ओके करके बंद कर दें और PuTTY को फिर से खोलें (या अपनी सेव की हुई bastion-tunnel सेशन लोड करें)।

बाएँ साइड वाले मेन्यू में जाएँ: Connection > SSH (ध्यान दें: SSH के अंदर नहीं, सीधे SSH वाले मेन नाम पर क्लिक करें)।

दाएँ तरफ "Don't start a shell or command at all" नाम का एक चेकबॉक्स दिखेगा। उस पर टिक (Check) कर दें।

(यह सेटिंग्स PuTTY को बोलती है कि Bastion पर Terminal Shell मत खोलो, सिर्फ टनल चालू रखो!)

वापस बाएँ मेन्यू में सबसे ऊपर Session पर जाएँ और Save दबा दें ताकि यह सेटिंग्स सेव हो जाए।

अब Open पर क्लिक करें!

<img width="600" height="542" alt="image" src="https://github.com/user-attachments/assets/b31268d9-1194-4175-9a3f-d6ba58fd20e8" />

again click on session and click on save

<img width="601" height="546" alt="image" src="https://github.com/user-attachments/assets/1d261402-907b-41f3-9181-52d54a8b19a2" />

Now click on Open

<img width="606" height="542" alt="image" src="https://github.com/user-attachments/assets/c470ad24-dbdc-4b3b-b5c6-e5569ec8ab87" />

Now without error putty screen is open

<img width="807" height="516" alt="image" src="https://github.com/user-attachments/assets/127fd392-0eb5-4ec4-8c3d-15098bb051c6" />

अगला स्टेप (मैजिक देखें):
इस बार PuTTY की काली विंडो बिना किसी एरर के खुली रहेगी (उसमें कोई टाइपिंग नहीं होगी, बस बैकग्राउंड में टनल चालू रहेगी)।

अब आपको अपनी दूसरी (नया) PuTTY खोलनी है:

Host Name: opc@localhost (या opc@127.0.0.1)

Port: 2222

Auth (Credentials): वही अपनी .ppk फ़ाइल अटैच करें।

Open पर क्लिक कर दें!

आप सीधे अपने Private Instance के अंदर पहुँच जाएँगी! इसे ट्राई कीजिए।

<img width="581" height="540" alt="image" src="https://github.com/user-attachments/assets/3fe22177-61ef-47d5-898a-eec795c0659b" />

after attaching .ppk file by clicking on auth-credentials, 

click on seesion give name and click on save

<img width="602" height="541" alt="image" src="https://github.com/user-attachments/assets/5bd81499-6f4c-49de-b57b-d227a8ac8b60" />

Now click on open

<img width="601" height="542" alt="image" src="https://github.com/user-attachments/assets/9555e4a5-f209-4c45-aa26-36595b1eab14" />

again error then follow these steps

2. PuTTY में IPv4 फोर्स करना (Loopback Conflict)
कभी-कभी Windows में 127.0.0.1 पर PuTTY IPv6 यूज़ करने की कोशिश करता है, जिससे पोर्ट 2222 से कनेक्शन रिफ्यूज हो जाता है।

इसे फ़िक्स करने के लिए:

दूसरी PuTTY खोलें।

Host Name: opc@127.0.0.1

Port: 2222

बाएँ मेन्यू में Connection > SSH > Tunnels पर जाएँ।

नीचे जो रेडियो बटन होते हैं, उनमें IPv4 वाले रेडियो बटन को सेलेक्ट कर दें (ताकि IPv6 बायपास हो जाए)।

Connection > SSH > Auth > Credentials में अपनी .ppk फ़ाइल अटैच करें।

Open पर क्लिक करें।

Now you are connected with your private vm without any public IP

<img width="821" height="517" alt="image" src="https://github.com/user-attachments/assets/03ea26a2-b5ad-4703-a070-c0f84bdb4600" />

<img width="1656" height="517" alt="image" src="https://github.com/user-attachments/assets/34f6205e-b501-43cd-90f0-408b9a7d56fc" />













