# Lab 24 – Creating an S3 Bucket

This lab demonstrates how to create an encrypted bucket and store objects in it.

---

## Objective

Create a bucket with default encryption, upload files, and organize them in a folder.

---

## Steps Performed

1. Created a general purpose bucket.

   ![Create bucket](images/create-bucket.png)

2. Set default encryption to SSE-S3.

   ![Default encryption](images/default-encryption.png)

   ![Bucket created](images/bucket-created.png)

3. Uploaded `coffee.jpg`.

   ![Upload object](images/upload-object.png)

   ![Object details](images/object-details.png)

4. Opened the file from the console.

   ![Open object](images/open-object.png)

5. Created a folder and uploaded `beach.jpg` to it.

   ![Create folder](images/create-folder.png)

   ![Folder contents](images/folder-contents.png)

   ![Open second object](images/open-second-object.png)

---

## Key Takeaways

- Bucket names are globally unique.
- New buckets block public access, and new objects are encrypted by default.
- Folders are really prefixes in the object name.
- The file opened from the console because the console used my credentials. The plain object URL did not work, which [Lab 25](../lab25-s3-bucket-policy/README.md) covers.

---

[Previous: Lab 23](../lab23-elasticache-redis/README.md) | [All labs](../README.md) | [Next: Lab 25](../lab25-s3-bucket-policy/README.md)
