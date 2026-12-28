# Lab 16 – Sharing Files with Elastic File System (EFS)

This lab demonstrates how to share one file system between instances in different Availability Zones.

---

## Objective

Create an EFS file system, mount it on two instances, and confirm that both see the same files.

---

## Steps Performed

1. Created a Regional file system with automatic backups, lifecycle management, and encryption at rest.

   ![File system settings](images/file-system-settings.png)

2. Created a security group for the file system and assigned it in each zone.

   ![Create security group](images/create-security-group.png)

   ![Assign security group](images/assign-security-group.png)

3. Confirmed that the file system was available.

   ![File system created](images/file-system-created.png)

4. Launched an instance in `us-east-2a` and edited its file system settings.

   ![Instance storage](images/instance-storage.png)

5. Launched a second instance in `us-east-2b`. For both, the console mounted the file system at `/mnt/efs/fs1` and created the security groups.

   ![Mount file system](images/mount-file-system.png)

6. Confirmed that the two instances were running in different zones.

   ![Two instances](images/two-instances.png)

7. Reviewed the network settings, which showed a mount target in each zone.

   ![Mount targets](images/mount-targets.png)

8. Checked the inbound rule. It allows NFS on port 2049 only from the instance security group.

   ![NFS inbound rule](images/nfs-inbound-rule.png)

9. Created a file from one instance.

   ![Create file](images/create-file.png)

10. Listed the directory from the other instance, and the file was there.

    ![Read file](images/read-file.png)

---

## Key Takeaways

- EFS can be mounted by many Linux instances in several zones. An EBS volume belongs to one zone.
- EFS grows automatically, and you pay for what you use.
- Lifecycle management moves files that are rarely used to cheaper storage.
- Allowing NFS from a security group is safer than allowing an IP range.
- Common uses include web content, shared data, and WordPress.

---

[Previous: Lab 15](../lab15-ebs-encryption/README.md) | [All labs](../README.md) | [Next: Lab 17](../lab17-application-load-balancer/README.md)
