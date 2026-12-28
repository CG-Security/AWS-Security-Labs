# Lab 1 – Creating an IAM User

This lab demonstrates how to create an IAM user and manage its permissions through a group, so the root account is not used for everyday work.

---

## Objective

Create a separate IAM user, add it to a group, and review the policy that grants its permissions.

---

## Steps Performed

1. Created an IAM user named `Jazzy` with console access and added it to a group.

   ![IAM user created](images/iam-user-created.png)

2. Reviewed the `AdministratorAccess` policy in JSON. `"Action": "*"` and `"Resource": "*"` allow every action on every resource.

   ![Administrator access policy](images/administrator-access-policy.png)

---

## Key Takeaways

- Avoid using the root account for daily tasks.
- Assign permissions to groups instead of individual users. They are easier to review and maintain.
- `AdministratorAccess` is convenient in a lab, but it is the opposite of least privilege. Production users should get only what they need.

---

[All labs](../README.md) | [Next: Lab 2](../lab02-password-policy/README.md)
