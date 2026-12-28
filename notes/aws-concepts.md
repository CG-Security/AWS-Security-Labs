# AWS Concepts

[All labs](../README.md)

Short reference notes that go with the labs.

**Contents:** [IAM](#iam) · [EC2 instance types](#ec2-instance-types) · [EC2 purchasing options](#ec2-purchasing-options) · [Scaling and availability](#scaling-and-availability) · [Load balancers](#load-balancers) · [Amazon Aurora](#amazon-aurora)

---

## IAM

| Term | Meaning |
|---|---|
| **User** | A person or application with long-term credentials |
| **Group** | A collection of users. Groups cannot contain other groups |
| **Policy** | A JSON document that defines permissions |
| **Role** | An identity with temporary credentials that a user or AWS service can assume |
| **Access key** | Credentials for the CLI or SDK |
| **AWS CLI** | Manages AWS from the command line |
| **AWS SDK** | Manages AWS from application code |

## EC2 instance types

| Type | Best for |
|---|---|
| **General purpose** | Web servers and code repositories. Balances compute, memory, and networking |
| **Compute optimized** | Batch processing, media transcoding, scientific modeling, machine learning, game servers |
| **Memory optimized** | Large in-memory data sets, databases, caches, real-time analytics |
| **Storage optimized** | High-speed access to local storage, such as transaction processing and data warehouses |
| **Accelerated computing** | GPUs and other hardware accelerators |
| **HPC optimized** | Large simulations and other high-performance computing |

## EC2 purchasing options

| Option | How it works | Best for |
|---|---|---|
| **On-Demand** | Pay for what you use, with no commitment | Short or unpredictable workloads |
| **Reserved Instances** | Commit to one or three years for a discount | Steady workloads, such as databases |
| **Savings Plans** | Commit to an hourly spend for one or three years | Steady use with more flexibility |
| **Spot Instances** | Spare capacity at a large discount. AWS can reclaim it with two minutes of notice | Batch jobs and other work that can be interrupted |
| **Dedicated Instances** | Hardware that is not shared with other customers | Isolation requirements |
| **Dedicated Hosts** | A whole physical server, with visibility into its sockets and cores | Software licenses and strict compliance |
| **Capacity Reservations** | Holds capacity in one zone. You pay whether or not you use it | Workloads that must be able to launch |

Do not run critical jobs or databases on Spot Instances.

## Scaling and availability

- **Vertical scaling:** Use a larger instance. Common for databases.
- **Horizontal scaling:** Add more instances. Common for distributed systems.
- **High availability:** Run in at least two Availability Zones, for example with a load balancer and an Auto Scaling group.

## Load balancers

| Type | Layer | Protocols |
|---|---|---|
| **Application (ALB)** | 7 | HTTP, HTTPS, WebSocket |
| **Network (NLB)** | 4 | TCP, TLS, UDP |
| **Gateway (GWLB)** | 3 | IP. Sends traffic through security appliances, such as firewalls |
| **Classic (CLB)** | 4 and 7 | Previous generation. Avoid it for new projects |

## Amazon Aurora

Aurora is a cloud database that is compatible with MySQL and PostgreSQL.

- AWS states up to 5 times the throughput of MySQL and 3 times that of PostgreSQL.
- Storage grows automatically and keeps six copies of the data across three Availability Zones.
- **Aurora Serverless** adjusts capacity automatically, which suits unpredictable workloads.

| Endpoint | Connects to |
|---|---|
| **Cluster (writer)** | The current primary instance. Follows it after a failover |
| **Reader** | Spreads read-only connections across the replicas |
| **Custom** | A chosen group of instances, such as those used for reports |
| **Instance** | One specific instance, for troubleshooting |

---

[All labs](../README.md)
