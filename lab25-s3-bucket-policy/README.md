# Lab 25 – Controlling Access with an S3 Bucket Policy

This lab demonstrates how Block Public Access and bucket policies work together to control who can read objects.

---

## Objective

Allow public read access to a test bucket on purpose, and understand each step that makes it possible.

---

## Steps Performed

1. Found that Block Public Access was on, then turned it off for this bucket.

   ![Block public access](images/block-public-access.png)

2. Opened the AWS Policy Generator.

   ![Policy generator](images/policy-generator.png)

3. Added a statement that allows `s3:GetObject` for everyone (`"Principal": "*"`) on `arn:aws:s3:::jazz-demo-s3-v5/*`.

   ![Policy statement](images/policy-statement.png)

4. Saved the policy to the bucket.

   ![Bucket policy](images/bucket-policy.png)

5. Opened the object with its public URL.

   ![Public access works](images/public-access-works.png)

---

## Key Takeaways

- Two separate changes were needed to make the object public. This protects against accidental exposure.
- The `/*` at the end of the ARN applies the policy to the objects, not to the bucket itself.
- `"Principal": "*"` means anyone on the internet. Use it only for content that is meant to be public.
- Public buckets are a common cause of data leaks. For a real site, keep the bucket private and use CloudFront.

---

[Previous: Lab 24](../lab24-s3-bucket/README.md) | [All labs](../README.md) | [Next: Lab 26](../lab26-s3-static-website/README.md)
