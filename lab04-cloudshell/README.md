# Lab 4 – Exploring AWS CloudShell

This lab demonstrates how to run AWS CLI commands from the browser without installing anything or creating access keys.

---

## Objective

Use CloudShell to run CLI commands and move a file from the cloud environment to a local machine.

---

## Steps Performed

1. Opened CloudShell and checked the preinstalled CLI with `aws --version`.

   ![CloudShell version](images/cloudshell-version.png)

2. Listed the IAM users in the account with `aws iam list-users`.

   ![CloudShell list users](images/cloudshell-list-users.png)

3. Created a test file, confirmed the working directory with `pwd`, then downloaded the file with **Actions > Download file** and the path `/home/cloudshell-user/demo.txt`.

   ![CloudShell download file](images/cloudshell-download-file.png)

---

## Key Takeaways

- CloudShell uses the permissions of the signed-in console user.
- It avoids storing long-term access keys on a local machine.
- It behaves like a normal Linux shell, so standard commands work.

---

[Previous: Lab 3](../lab03-access-keys/README.md) | [All labs](../README.md) | [Next: Lab 5](../lab05-iam-role-for-ec2/README.md)
