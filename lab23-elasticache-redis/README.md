# Lab 23 – Creating an ElastiCache Redis Cluster

This lab demonstrates how to create an in-memory cache and which settings secure it.

---

## Objective

Create a Redis OSS cluster and review its encryption and access control options.

---

## Steps Performed

1. Selected Redis OSS and chose to design a cluster cache with cluster mode disabled.

   ![Cache engine](images/cache-engine.png)

2. Configured a small `cache.t2.micro` node on port 6379 with no replicas.

   ![Cache settings](images/cache-settings.png)

3. Confirmed that the cluster was available.

   ![Cluster available](images/cluster-available.png)

4. Explored the security settings: encryption at rest, encryption in transit, and an AUTH token for access control.

   ![Security settings](images/security-settings.png)

---

## Key Takeaways

- A cache reduces the load on a database and speeds up reads.
- The first cluster was created **without** encryption or authentication, as its details page shows. These options are easiest to set at creation, so review them before launching.
- An AUTH token requires encryption in transit.
- Keep caches in private subnets, and allow access only from the application security group.

---

[Previous: Lab 22](../lab22-rds-mysql/README.md) | [All labs](../README.md) | [Next: Lab 24](../lab24-s3-bucket/README.md)
