# Lab 27 – S3 Versioning

This lab demonstrates how versioning protects files from being overwritten or deleted by accident.

---

## Objective

Enable versioning, replace a file, roll it back, and recover a deleted object.

---

## Steps Performed

1. Opened the bucket properties, where versioning was off, and enabled it.

   ![Bucket versioning](images/bucket-versioning.png)

2. Changed the page from "I love coffee" to "I HATE coffee" and uploaded it again.

   ![New version uploaded](images/new-version-uploaded.png)

   ![Updated page](images/updated-page.png)

3. Turned on **Show versions** to see both copies of `index.html`.

   ![Show versions](images/show-versions.png)

4. Permanently deleted the newer version to roll back.

   ![Delete version](images/delete-version.png)

5. Confirmed that the original page was back.

   ![Page restored](images/page-restored.png)

6. Deleted `coffee.jpg` without choosing a version. This only added a **delete marker**.

   ![Delete object](images/delete-object.png)

7. Confirmed that the original file still existed under **Show versions**, even though its URL returned an error.

   ![Delete marker](images/delete-marker.png)

   ![Access denied](images/access-denied.png)

8. Removed the delete marker, and the image came back.

   ![Image restored](images/image-restored.png)

---

## Key Takeaways

- Deleting an object without a version ID adds a delete marker. Deleting a specific version is **permanent**.
- Files uploaded before versioning was turned on have a version ID of `null`.
- Versioning helps recover from mistakes and ransomware. MFA Delete adds more protection.
- Every version is billed, so use lifecycle rules to remove old ones.

---

[Previous: Lab 26](../lab26-s3-static-website/README.md) | [All labs](../README.md) | [Next: Lab 28](../lab28-s3-replication/README.md)
