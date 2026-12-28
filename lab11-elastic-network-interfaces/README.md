# Lab 11 – Elastic Network Interfaces (ENI)

This lab demonstrates how to create a network interface and move it between instances, which is a simple form of failover.

---

## Objective

Create an ENI, attach it to one instance, then move it to another.

---

## Steps Performed

1. Launched two instances.

   ![Instances launched](images/instances-launched.png)

2. Noted that each one had its own public IP address.

   ![Public ips](images/public-ips.png)

3. Created a network interface named `DemoENI` in the same Availability Zone as the instances.

   ![Create ENI](images/create-eni.png)

   ![ENI list](images/eni-list.png)

4. Attached `DemoENI` to the first instance.

   ![Attach ENI](images/attach-eni.png)

5. Confirmed that the instance now had two interfaces, each with its own private IP address.

   ![ENI attached](images/eni-attached.png)

6. Detached the interface to simulate a failover.

   ![Detach ENI](images/detach-eni.png)

7. Attached the same interface to the second instance.

   ![Attach to second instance](images/attach-to-second-instance.png)

---

## Key Takeaways

- An ENI is a virtual network card. It keeps its private IP address, MAC address, and security groups when it moves.
- An ENI is tied to one Availability Zone and can only be attached to instances in that zone.
- Moving an ENI redirects traffic for a private IP address to a standby instance.

---

[Previous: Lab 10](../lab10-ec2-placement-groups/README.md) | [All labs](../README.md) | [Next: Lab 12](../lab12-ec2-hibernate/README.md)
