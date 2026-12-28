# Lab 26 – Hosting a Static Website on S3

This lab demonstrates how to host a simple website without a server.

---

## Objective

Enable static website hosting and publish a home page.

---

## Steps Performed

1. Enabled static website hosting and set `index.html` as the index document.

   ![Enable website hosting](images/enable-website-hosting.png)

2. Uploaded `index.html`.

   ![Upload index](images/upload-index.png)

3. Opened the bucket website endpoint and saw the page.

   ![Website](images/website.png)

4. Opened `beach.jpg` through the same site.

   ![Website image](images/website-image.png)

---

## Key Takeaways

- The objects must be readable by the public. See [Lab 25](../lab25-s3-bucket-policy/README.md).
- A `403 Forbidden` error usually means that the bucket policy or Block Public Access is still blocking requests.
- S3 website endpoints support only HTTP. Put CloudFront in front of the bucket for HTTPS.

---

[Previous: Lab 25](../lab25-s3-bucket-policy/README.md) | [All labs](../README.md) | [Next: Lab 27](../lab27-s3-versioning/README.md)
