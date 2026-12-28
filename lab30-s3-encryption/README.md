# Lab 30 – S3 Encryption

This lab demonstrates how to use and change server-side encryption for a bucket and for single objects.

---

## Objective

Compare SSE-S3 and SSE-KMS and see what happens when the encryption of an object changes.

---

## Steps Performed

1. Created a bucket with versioning enabled.

   ![Create bucket](images/create-bucket.png)

   ![Enable versioning](images/enable-versioning.png)

2. Set the default encryption to SSE-S3.

   ![Default encryption](images/default-encryption.png)

3. Uploaded `coffee.jpg` and confirmed that it was encrypted with SSE-S3.

   ![Object encryption](images/object-encryption.png)

4. Edited the encryption of the object. The console warned that this creates a new version.

   ![Edit encryption](images/edit-encryption.png)

5. Switched to SSE-KMS with the default `aws/s3` key.

   ![Choose KMS key](images/choose-kms-key.png)

6. Confirmed that the object now had two versions.

   ![Two versions](images/two-versions.png)

7. Reviewed the option to set encryption for a single object during upload, using `beach.jpg`.

   ![Encryption at upload](images/encryption-at-upload.png)

---

## Comparing the Options

| Type | Who manages the key | Use it when |
|---|---|---|
| **SSE-S3** | Amazon S3 | Basic encryption is enough. This is the default |
| **SSE-KMS** | AWS KMS | You need access control and CloudTrail logs for key use |
| **DSSE-KMS** | AWS KMS, with two layers of encryption | Compliance rules require two layers |
| **SSE-C** | You supply the key with each request | You must manage the keys yourself |

---

## Key Takeaways

- Changing the encryption creates a new version. The old version keeps its original encryption.
- To read an SSE-KMS object, a user needs permission for both the object and the key.
- A bucket policy can also deny requests that do not use HTTPS, which protects data in transit.

---

[Previous: Lab 29](../lab29-s3-event-notifications/README.md) | [All labs](../README.md) | [Next: Lab 31](../lab31-s3-access-logs/README.md)
