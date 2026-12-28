# Lab 8 – Launching a Web Server on EC2

This lab demonstrates how to launch a Linux instance and install a web server automatically with a user data script.

---

## Objective

Launch an EC2 instance that is ready to serve a web page as soon as it starts.

---

## Steps Performed

1. Selected Amazon Linux as the machine image.

   ![Choose AMI](images/choose-ami.png)

2. Chose the `t2.micro` instance type, which was eligible for the Free Tier.

   ![Instance type](images/instance-type.png)

3. Created an RSA key pair for SSH access.

   ![Create key pair](images/create-key-pair.png)

4. Reviewed the network settings and created a security group.

   ![Network settings](images/network-settings.png)

5. Configured storage. The volume is set to be deleted when the instance is terminated.

   ![Configure storage](images/configure-storage.png)

   ![Storage details](images/storage-details.png)

6. Added a user data script that runs once, on first boot:

   ```bash
   #!/bin/bash
   yum update -y
   yum install -y httpd
   systemctl start httpd
   systemctl enable httpd
   echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
   ```

7. Launched the instance and confirmed that it was running.

   ![Instance running](images/instance-running.png)

8. Reviewed the instance details, including its public and private addresses.

   ![Instance details](images/instance-details.png)

9. Checked the **Security** tab to see which security group was attached.

   ![Instance security](images/instance-security.png)

10. Opened `http://<public-ip>` in a browser and saw the web page.

    ![Web page](images/web-page.png)

---

## Key Takeaways

- User data automates setup, so every instance starts out the same.
- The public IP changes when an instance is stopped and started. The private IP stays the same. An Elastic IP gives a fixed public address.
- Allowing SSH from `0.0.0.0/0` exposes port 22 to the whole internet. Limit it to a known IP address outside of a lab.
- The page uses HTTP, so traffic is not encrypted. A production site should use HTTPS.

---

[Previous: Lab 7](../lab07-aws-budgets/README.md) | [All labs](../README.md) | [Next: Lab 9](../lab09-security-groups-and-ssh/README.md)
