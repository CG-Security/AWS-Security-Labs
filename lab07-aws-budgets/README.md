# Lab 7 – Setting Up Billing Alerts with AWS Budgets

This lab demonstrates how to set up cost alerts before launching resources.

---

## Objective

Create budgets that send an email when spending goes over the Free Tier or a monthly limit.

---

## Steps Performed

1. Created a **zero spend budget**, which sends an alert once spending exceeds $0.01.

   ![Zero spend budget](images/zero-spend-budget.png)

2. Created a **monthly cost budget** with a limit of $10.

   ![Monthly cost budget](images/monthly-cost-budget.png)

---

## Key Takeaways

- Set up budgets before creating any resources.
- A budget sends alerts. It does not stop spending by default.
- Unexpected charges can also be a sign of a compromised account.

---

[Previous: Lab 6](../lab06-iam-audit-reports/README.md) | [All labs](../README.md) | [Next: Lab 8](../lab08-ec2-web-server/README.md)
