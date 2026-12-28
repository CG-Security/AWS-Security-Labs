# Lab 13 – EBS Volumes and Snapshots

This lab demonstrates how to add storage to an instance, back it up, and restore it in another Availability Zone.

---

## Objective

Create and attach an encrypted volume, take a snapshot, and restore the snapshot in a different zone.

---

## Steps Performed

1. Launched an instance with an 8 GiB root volume.

   ![Root volume](images/root-volume.png)

2. Created a 2 GiB `gp2` volume with encryption enabled, in the same zone as the instance (`us-east-2a`).

   ![Create volume](images/create-volume.png)

   ![Volume created](images/volume-created.png)

3. Attached the new volume to the instance.

   ![Attach volume](images/attach-volume.png)

4. Confirmed that both volumes were attached.

   ![Volumes attached](images/volumes-attached.png)

5. Created a snapshot of the 8 GiB volume.

   ![Create snapshot](images/create-snapshot.png)

   ![Snapshot completed](images/snapshot-completed.png)

6. Used the snapshot to create a new volume in another zone, `us-east-2c`.

   ![Create volume from snapshot](images/create-volume-from-snapshot.png)

   ![Restored volume](images/restored-volume.png)

---

## Snapshot Features

| Feature | Purpose |
|---|---|
| **Snapshot Archive** | Storage that is up to 75% cheaper. Restoring takes 24 to 72 hours |
| **Recycle Bin** | Keeps deleted snapshots for 1 day to 1 year, in case of accidental deletion |
| **Fast Snapshot Restore** | Removes the delay on first use. Expensive |

---

## Key Takeaways

- EBS is network storage that works like a removable drive. A volume is tied to one Availability Zone.
- Most volumes attach to one instance at a time. Multi-Attach on `io1` and `io2` volumes is the exception.
- By default, the root volume is deleted when an instance is terminated, and other attached volumes are kept.
- Snapshots are the way to move a volume to another zone or Region, which makes them useful for disaster recovery.

---

[Previous: Lab 12](../lab12-ec2-hibernate/README.md) | [All labs](../README.md) | [Next: Lab 14](../lab14-amazon-machine-images/README.md)
