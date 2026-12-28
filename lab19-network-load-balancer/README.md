# Lab 19 – Creating a Network Load Balancer (NLB)

This lab demonstrates how to load balance TCP traffic at layer 4.

---

## Objective

Create an NLB that forwards TCP traffic to EC2 instances.

---

## Steps Performed

1. Mapped the load balancer to three Availability Zones.

   ![Network mapping](images/network-mapping.png)

2. Created a security group and attached it to the load balancer.

   ![Create security group](images/create-security-group.png)

   ![Attach security group](images/attach-security-group.png)

3. Created a target group that uses TCP on port 80 and registered two instances.

   ![Create target group](images/create-target-group.png)

   ![Target group created](images/target-group-created.png)

4. Set the listener to forward TCP on port 80 to the target group.

   ![Listener](images/listener.png)

5. Confirmed that the load balancer was active.

   ![NLB active](images/nlb-active.png)

---

## Key Takeaways

- An NLB handles TCP, UDP, and TLS at very high volume with low latency.
- It has one static IP address per Availability Zone and supports Elastic IPs. This helps when a firewall needs a fixed address.
- A security group can only be used if at least one is added when the NLB is created.
- Choose an ALB for HTTP routing features, and an NLB for speed or static IP addresses.

---

[Previous: Lab 18](../lab18-securing-the-alb/README.md) | [All labs](../README.md) | [Next: Lab 20](../lab20-auto-scaling-groups/README.md)
