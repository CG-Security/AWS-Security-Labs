# Lab 15 – Encrypting an Unencrypted EBS Volume

This lab demonstrates how to encrypt existing data, since encryption cannot be turned on for a volume that already exists.

---

## Objective

Use a snapshot to turn unencrypted storage into encrypted storage with an AWS KMS key.

---

## Steps Performed

1. Created a volume without encryption.

   ![Create unencrypted volume](images/create-unencrypted-volume.png)

2. Took an unencrypted snapshot as the starting point.

   ![Unencrypted snapshot](images/unencrypted-snapshot.png)

3. Copied the snapshot and enabled encryption with the default `aws/ebs` KMS key.

   ![Copy with encryption](images/copy-with-encryption.png)

4. Confirmed that the copy was encrypted. Any volume created from it is encrypted too.

   ![Encrypted snapshot](images/encrypted-snapshot.png)

5. Tested a shortcut: when creating a volume directly from the *unencrypted* snapshot, encryption can be enabled in the same step.

   ![Encrypt during creation](images/encrypt-during-creation.png)

---

## Process

```text
Unencrypted volume > Unencrypted snapshot > Encrypted copy > Encrypted volume
```

---

## Key Takeaways

- An existing volume cannot be encrypted in place. Go through a snapshot instead.
- Volumes created from an encrypted snapshot are always encrypted.
- Encryption covers data at rest, data moving between the instance and the volume, and all later snapshots.
- Turning on **EBS encryption by default** for the Region prevents this problem.

---

[Previous: Lab 14](../lab14-amazon-machine-images/README.md) | [All labs](../README.md) | [Next: Lab 16](../lab16-elastic-file-system/README.md)
