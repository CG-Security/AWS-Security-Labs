# Lab 22 – Creating an RDS MySQL Database

This lab demonstrates how to create a managed MySQL database and connect to it from a local machine.

---

## Objective

Launch an RDS for MySQL instance, control access with a security group, and test the connection.

---

## Steps Performed

1. Chose **Standard create** and the MySQL engine.

   ![Choose engine](images/choose-engine.png)

2. Enabled public access so I could connect from my computer, and created a new security group.

   ![Connectivity settings](images/connectivity-settings.png)

3. Reviewed the estimated monthly cost.

   ![Estimated cost](images/estimated-cost.png)

4. Created the database and waited for it to become available.

   ![Database creating](images/database-creating.png)

5. Copied the endpoint.

   ![Database endpoint](images/database-endpoint.png)

6. Connected on port 3306 with the Sqlectron client.

   ![Connection test](images/connection-test.png)

7. Confirmed access to the `mydb` database.

   ![Connected database](images/connected-database.png)

---

## Key Takeaways

- RDS handles patching, backups, and failover.
- Public access was used only for this lab. A production database belongs in a private subnet and should accept traffic only from the application security group.
- SSL was off in the client during this test. Require TLS for real connections.
- Read replicas improve read performance. Multi-AZ improves availability.
- A stopped database still has storage charges, and AWS starts it again after seven days. For longer breaks, take a snapshot and delete the instance.

---

[Previous: Lab 21](../lab21-auto-scaling-policies/README.md) | [All labs](../README.md) | [Next: Lab 23](../lab23-elasticache-redis/README.md)
