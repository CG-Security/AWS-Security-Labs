# Lab 12 – EC2 Hibernate

This lab demonstrates how hibernation saves the contents of memory so an instance can continue where it left off.

---

## Objective

Hibernate an instance and use its uptime to confirm that it resumed instead of rebooting.

---

## Steps Performed

1. Encrypted the root EBS volume, which hibernation requires.

   ![Encrypted root volume](images/encrypted-root-volume.png)

2. Enabled **Stop - Hibernate behavior** when launching the instance.

   ![Enable hibernation](images/enable-hibernation.png)

3. Connected and checked the uptime, which was 1 minute.

   ![Uptime before](images/uptime-before.png)

4. Hibernated the instance.

   ![Hibernate instance](images/hibernate-instance.png)

5. Confirmed that it had stopped.

   ![Instance stopped](images/instance-stopped.png)

6. Started it again and rechecked the uptime. It showed 4 minutes instead of starting over, so the instance had resumed.

   ![Uptime after](images/uptime-after.png)

---

## Key Takeaways

- Hibernation writes RAM to the root volume, so the volume must be **EBS**, **encrypted**, and large enough to hold the memory.
- Encryption matters because memory can contain passwords and keys.
- While hibernated, there is no compute charge, but EBS storage still costs money.
- It suits applications that take a long time to start.

---

[Previous: Lab 11](../lab11-elastic-network-interfaces/README.md) | [All labs](../README.md) | [Next: Lab 13](../lab13-ebs-volumes-and-snapshots/README.md)
