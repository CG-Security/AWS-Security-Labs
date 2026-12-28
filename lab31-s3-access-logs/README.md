# Lab 31 – S3 Server Access Logs

This lab demonstrates how to record requests made to a bucket for auditing.

---

## Objective

Send access logs from one bucket to a separate logging bucket.

---

## Steps Performed

1. Created a bucket named `s3-access-logs-jazzy-v3` to store the logs.

   ![Logging bucket](images/logging-bucket.png)

2. Enabled server access logging on `demo-encryption-jazzy-v2` and chose the logging bucket as the destination.

   ![Enable logging](images/enable-logging.png)

3. Generated some traffic for the logs to record.

---

## Key Takeaways

- Logs include both allowed and denied requests, which helps with investigations.
- **Never** use the same bucket as source and destination. The logs would create more logs in a loop, along with a growing bill.
- The console updates the policy on the logging bucket so S3 can write to it.
- Logs can take a few hours to arrive, and delivery is not guaranteed. Use CloudTrail data events when you need a more complete record.
- Amazon Athena can search the logs.

---

[Previous: Lab 30](../lab30-s3-encryption/README.md) | [All labs](../README.md) | [Next: Lab 32](../lab32-s3-presigned-urls/README.md)
