1. create 2 VMs in public subnet with paste cloud-init-script option

### Advanced Options (Auto Web Server Setup via Cloud-Init)

1. Scroll down and click **Show Advanced Options**.

2. Open the **Management** tab.

3. In the **User Data** section, select **Paste Cloud-Init Script**.

4. Paste the following code in the text box. This script will automatically install and start the **Apache HTTP Server** during instance provisioning.

```bash
#!/bin/bash
# Update and Install Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# Firewall rule to allow Port 80
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Custom Index Page
echo "<h1>Welcome to Web-Server-1</h1>" | sudo tee /var/www/html/index.html

```
<img width="1916" height="772" alt="image" src="https://github.com/user-attachments/assets/4551da03-d8a6-4f73-8d9a-810bf6ed8a76" />
