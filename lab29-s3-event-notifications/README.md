# Lab 29 – S3 Event Notifications with SQS

This lab demonstrates how to send a message to a queue whenever a file is uploaded, and how to fix the permission error that comes up first.

---

## Objective

Send S3 upload events to an Amazon SQS queue.

---

## Steps Performed

1. Created a bucket.

   ![Create bucket](images/create-bucket.png)

2. Started an event notification for all object create events.

   ![Create event notification](images/create-event-notification.png)

3. Created a standard SQS queue named `DemoS3Notification` as the destination.

   ![Create queue](images/create-queue.png)

4. Tried to save the notification and got an error: *Unable to validate the following destination configurations*.

   ![Permission error](images/permission-error.png)

5. Checked the access policy on the queue. Only the account owner was allowed to use it, so S3 could not send messages.

   ![Default queue policy](images/default-queue-policy.png)

6. Changed the policy to allow `sqs:SendMessage`, then saved the notification.

   ![Updated queue policy](images/updated-queue-policy.png)

7. Confirmed that S3 sent a test message.

   ![Test message](images/test-message.png)

8. Uploaded `coffee.jpg` and found the event in the queue, with the file name in the `key` field.

   ![Upload event](images/upload-event.png)

---

## Safer Queue Policy

This version accepts messages only from S3, and only for one bucket in one account. Replace the placeholders with your own values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-2:<account-id>:DemoS3Notification",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::<bucket-name>" },
        "StringEquals": { "aws:SourceAccount": "<account-id>" }
      }
    }
  ]
}
```

---

## Key Takeaways

- The destination needs a resource policy that lets S3 send messages to it.
- The lab policy uses `"Principal": "*"`, which lets anyone send messages. That is not acceptable in production. A safer version is below.
- Events can also go to SNS, Lambda, or EventBridge.
- Upload events can start security tasks, such as malware scans of new files.

---

[Previous: Lab 28](../lab28-s3-replication/README.md) | [All labs](../README.md) | [Next: Lab 30](../lab30-s3-encryption/README.md)
