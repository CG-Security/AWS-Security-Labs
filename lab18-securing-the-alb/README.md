# Lab 18 – Securing an Application Load Balancer

This lab demonstrates how to stop users from bypassing the load balancer and reaching the instances directly.

---

## Objective

Allow web traffic to the instances only from the load balancer, then add a custom listener rule.

---

## Steps Performed

1. Reviewed the security group on the instances. It allowed HTTP from anywhere.

   ![Open inbound rules](images/open-inbound-rules.png)

2. Deleted that rule and added one that allows HTTP only from the load balancer security group, `demo-sg-load-balancer`.

   ![Restrict to ALB](images/restrict-to-alb.png)

3. Tested the public IP address of an instance. The connection timed out, as expected.

   ![Direct access blocked](images/direct-access-blocked.png)

4. Tested the DNS name of the load balancer, which still worked.

   ![ALB access works](images/alb-access-works.png)

5. Added a listener rule that returns a fixed `404` response for the `/error` path.

   ![Fixed response rule](images/fixed-response-rule.png)

6. Opened `/error` and saw the custom message.

   ![Custom error](images/custom-error.png)

---

## Key Takeaways

- Using a security group as the source is more reliable than an IP address, because it keeps working when addresses change.
- Forcing traffic through the load balancer means that controls such as AWS WAF and TLS cannot be skipped.
- Listener rules can answer requests without sending them to an instance.
- SSH is still open to `0.0.0.0/0` in this lab. That should be restricted next.

---

[Previous: Lab 17](../lab17-application-load-balancer/README.md) | [All labs](../README.md) | [Next: Lab 19](../lab19-network-load-balancer/README.md)
