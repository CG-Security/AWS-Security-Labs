# Lab 9 – Security Groups and Connecting to EC2

This lab demonstrates how security groups control traffic to an instance, and two ways to connect to it.

---

## Objective

Review inbound rules and connect to an instance with SSH and with EC2 Instance Connect.

---

## Steps Performed

1. Reviewed the inbound rules, which allow HTTP on port 80 and SSH on port 22.

   ![Inbound rules](images/inbound-rules.png)

2. Tried to connect with the downloaded key. SSH rejected it at first because the key file permissions were too open. After limiting the file to my own account, the connection worked:

   ```powershell
   ssh -i ".\EC2 2 Tutorial.pem" ec2-user@<public-ip>
   ```

   ![SSH connected](images/ssh-connected.png)

3. Connected again with **EC2 Instance Connect**, which runs in the browser and does not need a stored key.

   ![Instance connect](images/instance-connect.png)

4. Ran `whoami` and `ping` to confirm the session and outbound access.

   ![Instance connect session](images/instance-connect-session.png)

---

## Key Takeaways

- Security groups contain only **allow** rules. Anything not allowed is denied.
- They are **stateful**. If inbound traffic is allowed, the response is allowed out automatically.
- The source can be an IP range or another security group.
- A private key should be readable only by its owner, and SSH enforces this.
- A connection timeout usually points to a security group. A "connection refused" error usually points to the application.
- Both rules here are open to `0.0.0.0/0`. In production, limit SSH to known addresses or use Session Manager.

---

[Previous: Lab 8](../lab08-ec2-web-server/README.md) | [All labs](../README.md) | [Next: Lab 10](../lab10-ec2-placement-groups/README.md)
