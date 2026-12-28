# Lab 17 – Creating an Application Load Balancer (ALB)

This lab demonstrates how to spread web traffic across several instances with a load balancer.

---

## Objective

Create an ALB that sends HTTP requests to two EC2 instances.

---

## Steps Performed

1. Launched two web server instances.

   ![Two instances](images/two-instances.png)

2. Chose **Application Load Balancer** from the load balancer types.

   ![Load balancer types](images/load-balancer-types.png)

3. Mapped the load balancer to three Availability Zones.

   ![Network mapping](images/network-mapping.png)

4. Created a security group that allows HTTP and added it to the load balancer.

   ![Security group rules](images/security-group-rules.png)

   ![Security group created](images/security-group-created.png)

   ![Attach security group](images/attach-security-group.png)

5. Created a target group and registered both instances.

   ![Create target group](images/create-target-group.png)

   ![Register targets](images/register-targets.png)

   ![Target group created](images/target-group-created.png)

6. Set the listener to forward HTTP on port 80 to the target group.

   ![Listener](images/listener.png)

7. Confirmed that the load balancer was active.

   ![ALB active](images/alb-active.png)

8. Opened the DNS name of the load balancer. Refreshing the page switched between the two instances.

   ![First instance response](images/first-instance-response.png)

   ![Second instance response](images/second-instance-response.png)

9. Checked the target group, which showed both instances as healthy.

   ![Healthy targets](images/healthy-targets.png)

---

## Key Takeaways

- Users connect to one DNS name and never need to know the instance addresses.
- Health checks stop traffic from going to a failed instance.
- An ALB works at layer 7, so it can route by path, hostname, or header.
- At this point, the instances can still be reached directly. [Lab 18](../lab18-securing-the-alb/README.md) fixes that.

---

[Previous: Lab 16](../lab16-elastic-file-system/README.md) | [All labs](../README.md) | [Next: Lab 18](../lab18-securing-the-alb/README.md)
