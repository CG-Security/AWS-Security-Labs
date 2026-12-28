# Lab 10 – EC2 Placement Groups

This lab demonstrates how to control where EC2 instances are placed on AWS hardware.

---

## Objective

Create one placement group for each strategy and understand when to use it.

---

## Steps Performed

1. Created `my-high-performance-group` for the **cluster** strategy.

   ![Cluster group](images/cluster-group.png)

2. Created `my-critical-group` with the **spread** strategy at rack level.

   ![Spread group](images/spread-group.png)

3. Created `my-distributed-group` with the **partition** strategy and four partitions.

   ![Partition group](images/partition-group.png)

---

## Comparing the Strategies

| Strategy | Placement | Best for |
|---|---|---|
| **Cluster** | Close together in one Availability Zone | High-performance computing and low latency |
| **Spread** | Each instance on separate hardware, across zones if needed | Small numbers of critical instances |
| **Partition** | Groups of instances on separate racks, across zones if needed | Large distributed systems such as Hadoop, Cassandra, and Kafka |

---

## Key Takeaways

- Choose the strategy based on whether the workload needs speed or fault tolerance.
- A cluster group is fast, but all of its instances are in one Availability Zone and can fail together.

---

[Previous: Lab 9](../lab09-security-groups-and-ssh/README.md) | [All labs](../README.md) | [Next: Lab 11](../lab11-elastic-network-interfaces/README.md)
