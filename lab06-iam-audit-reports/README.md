# Lab 6 – Auditing IAM with Credential Reports and Last Accessed Data

This lab demonstrates how to use built-in IAM tools to review account security and find unused permissions.

---

## Objective

Generate a credential report, act on what it shows, and review which services a user has actually used.

---

## Steps Performed

1. Generated and downloaded the IAM credential report.

   ![Credential report](images/credential-report.png)

2. Reviewed the report. It showed that MFA was active for the root user but not for the IAM user `Jazzy`.

   ![Credential report results](images/credential-report-results.png)

3. Fixed the finding by assigning an MFA device.

   ![MFA assigned](images/mfa-assigned.png)

4. Opened the **Last Accessed** tab for the user to see which services were used and which policy allowed each one.

   ![Last accessed](images/last-accessed.png)

---

## Key Takeaways

- The **credential report** covers the whole account: every user, password age, access key age, and MFA status.
- **Last accessed** data (formerly Access Advisor) covers one user at a time and supports least privilege.
- The user had access to 418 services but used only a few. That gap shows how much could be removed.
- Regular reviews catch missing MFA and unused access before they become a problem.

---

[Previous: Lab 5](../lab05-iam-role-for-ec2/README.md) | [All labs](../README.md) | [Next: Lab 7](../lab07-aws-budgets/README.md)
