# Lab 5 – Using an IAM Role with EC2

This lab demonstrates how to give an EC2 instance access to AWS services through an IAM role instead of stored access keys.

---

## Objective

Create a role that EC2 can assume, attach it to an instance, and confirm that the instance can call AWS without hard-coded credentials.

---

## Steps Performed

1. Created a role with **AWS service** as the trusted entity and **EC2** as the use case.

   ![Select trusted entity](images/select-trusted-entity.png)

2. Named the role `DemoRoleForEC2` and attached the `IAMReadOnlyAccess` policy. The trust policy lets `ec2.amazonaws.com` call `sts:AssumeRole`.

   ![Role review](images/role-review.png)

3. Confirmed that the role was created.

   ![Roles list](images/roles-list.png)

4. Connected to an EC2 instance and ran `aws iam list-users`. It failed because the instance had no credentials.

   ![No credentials error](images/no-credentials-error.png)

5. Attached the role with **Actions > Security > Modify IAM role**.

   ![Attach role](images/attach-role.png)

6. Ran the same command again. It worked without running `aws configure`.

   ![List users success](images/list-users-success.png)

---

## Key Takeaways

- Roles provide temporary credentials that AWS rotates automatically.
- Never run `aws configure` with personal keys on an EC2 instance. Anyone with access to the instance could read them.
- A read-only policy was enough for this test, which follows least privilege.

---

[Previous: Lab 4](../lab04-cloudshell/README.md) | [All labs](../README.md) | [Next: Lab 6](../lab06-iam-audit-reports/README.md)
