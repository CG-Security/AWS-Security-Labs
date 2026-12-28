# Lab 32 – S3 Presigned URLs

This lab demonstrates how to share a private object for a limited time without making the bucket public.

---

## Objective

Create a temporary link to a private file and test it.

---

## Steps Performed

1. Tried to open `ai.jpg` with its object URL and got an **Access Denied** error, because the bucket is private.

   ![Access denied](images/access-denied.png)

2. Selected **Object actions > Share with a presigned URL** and set it to expire after 10 minutes.

   ![Create presigned URL](images/create-presigned-url.png)

3. Opened the link in a private browser window, and the image loaded.

   ![Presigned URL works](images/presigned-url-works.png)

---

## Key Takeaways

- A presigned URL carries the permissions of whoever created it.
- Anyone with the link can use it until it expires, so treat it like a password and keep the time short.
- The link contains a signature and, with temporary credentials, a session token. Hide both in screenshots and documents, as done here.
- It is safer than making a bucket public when you need to share one file or accept one upload.

---

[Previous: Lab 31](../lab31-s3-access-logs/README.md) | [All labs](../README.md)
