# Lab 28 – S3 Cross-Region Replication

This lab demonstrates how to copy objects automatically to a bucket in another AWS Region.

---

## Objective

Replicate objects from `us-east-2` to `us-west-1` and see how versions and deletions are handled.

---

## Steps Performed

1. Created an origin bucket in `us-east-2` and a replica bucket in `us-west-1`.

   ![Two buckets](images/two-buckets.png)

2. Uploaded `beach.jpg` to the origin bucket before setting up replication.

   ![First upload](images/first-upload.png)

3. Created a replication rule for the entire bucket, with the replica bucket as the destination.

   ![Replication rule](images/replication-rule.png)

   ![Rule destination](images/rule-destination.png)

   ![Rule created](images/rule-created.png)

4. Uploaded files to the origin bucket and confirmed that they appeared in the replica.

   ![Origin objects](images/origin-objects.png)

   ![Replica objects](images/replica-objects.png)

5. Compared the buckets and found that the version IDs matched.

   ![Replica versions](images/replica-versions.png)

   ![Origin versions](images/origin-versions.png)

6. Uploaded `beach.jpg` again. The new version was replicated too.

   ![Upload new version](images/upload-new-version.png)

   ![Origin new version](images/origin-new-version.png)

   ![Replica new version](images/replica-new-version.png)

7. Enabled **delete marker replication**.

   ![Delete marker replication](images/delete-marker-replication.png)

8. Deleted `coffee.jpg` from the origin, and the delete marker appeared in the replica.

   ![Delete from origin](images/delete-from-origin.png)

   ![Replica delete marker](images/replica-delete-marker.png)

---

## Key Takeaways

- Both buckets need versioning, and S3 needs an IAM role to copy the objects.
- Only objects uploaded **after** the rule is created are replicated. Use S3 Batch Replication for older ones.
- Delete markers are replicated only if you turn that on. Permanent deletions are never replicated, which protects the copy from malicious deletion.
- Cross-Region Replication supports disaster recovery, compliance, and lower latency.

---

[Previous: Lab 27](../lab27-s3-versioning/README.md) | [All labs](../README.md) | [Next: Lab 29](../lab29-s3-event-notifications/README.md)
