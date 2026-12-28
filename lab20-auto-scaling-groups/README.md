# Lab 20 – Creating an Auto Scaling Group

This lab demonstrates how to keep the right number of instances running automatically.

---

## Objective

Create a launch template and an Auto Scaling group, connect it to a target group, and scale it manually.

---

## Steps Performed

1. Created a launch template with Amazon Linux, `t2.micro`, and a user data script that sets up a web server.

   ![Launch template AMI](images/launch-template-ami.png)

   ![Launch template instance type](images/launch-template-instance-type.png)

2. Created an Auto Scaling group named `DemoASG` from the template.

   ![Choose launch template](images/choose-launch-template.png)

3. Set it to launch across three Availability Zones.

   ![Network settings](images/network-settings.png)

4. Attached the load balancer target group and turned on Elastic Load Balancing health checks.

   ![Attach target group](images/attach-target-group.png)

   ![Health checks](images/health-checks.png)

5. Confirmed that the group launched its first instance automatically.

   ![ASG created](images/asg-created.png)

   ![Activity history](images/activity-history.png)

6. Connected to the new instance.

   ![Instance session](images/instance-session.png)

7. Raised the desired and maximum capacity to 2.

   ![Group size](images/group-size.png)

8. Confirmed that a second healthy instance was launched in a different zone.

   ![Scale out activity](images/scale-out-activity.png)

   ![Two healthy instances](images/two-healthy-instances.png)

---

## Key Takeaways

- **Minimum**, **desired**, and **maximum** capacity control how far the group can scale.
- If an instance fails a health check, the group replaces it.
- Spreading instances across zones keeps the application running if one zone fails.
- To delete the instances, delete the group. If you only terminate them, the group launches replacements.

---

[Previous: Lab 19](../lab19-network-load-balancer/README.md) | [All labs](../README.md) | [Next: Lab 21](../lab21-auto-scaling-policies/README.md)
