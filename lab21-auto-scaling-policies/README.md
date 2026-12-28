# Lab 21 – Auto Scaling Policies

This lab demonstrates how to scale automatically based on CPU use.

---

## Objective

Create a target tracking policy, put an instance under load, and watch the group respond.

---

## Steps Performed

1. Created a target tracking policy that keeps average CPU use at 40%.

   ![Target tracking policy](images/target-tracking-policy.png)

2. Checked the CPU before the test.

   ![Monitoring before](images/monitoring-before.png)

3. Installed the `stress` tool on the instance and used it to raise CPU use.

   ![Install stress](images/install-stress.png)

4. Watched the CPU use start to climb.

   ![CPU increasing](images/cpu-increasing.png)

5. The group had one instance before the test.

   ![One instance](images/one-instance.png)

6. A second instance was added after CPU use passed the target.

   ![Two instances](images/two-instances.png)

7. Viewed the alarm that AWS created in CloudWatch to trigger the scaling.

   ![CloudWatch alarm](images/cloudwatch-alarm.png)

8. Checked the CPU at its peak, then rebooted the instance to end the test.

   ![CPU peak](images/cpu-peak.png)

9. Confirmed that CPU use dropped and the alarm returned to **OK**.

   ![Alarm ok](images/alarm-ok.png)

---

## Key Takeaways

- Target tracking works like a thermostat. You choose the value, and AWS adds or removes instances to hold it.
- AWS creates and manages the CloudWatch alarms.
- Set a sensible maximum. Otherwise, an attack or a bug could increase costs.
- A sudden rise in CPU use can also mean a compromise, such as cryptomining.

---

[Previous: Lab 20](../lab20-auto-scaling-groups/README.md) | [All labs](../README.md) | [Next: Lab 22](../lab22-rds-mysql/README.md)
