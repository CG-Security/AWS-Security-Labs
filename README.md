# AWS Security Labs

Hands-on AWS labs with a focus on security: least privilege, encryption, MFA, network controls, logging, and secure access. Each lab includes the steps I took, screenshots, and key takeaways.

I built these while studying for the AWS Certified Solutions Architect – Associate exam.

---

## Labs

### Identity and Access Management

| Lab | Topic | Skills |
|---|---|---|
| 1 | [Creating an IAM User](lab01-iam-user/README.md) | IAM users, groups, policies |
| 2 | [Implementing a Secure Password Policy and Enabling MFA](lab02-password-policy/README.md) | Password policy, root MFA |
| 3 | [Creating Access Keys in AWS IAM for CLI Configuration](lab03-access-keys/README.md) | AWS CLI, access key safety |
| 4 | [Exploring AWS CloudShell](lab04-cloudshell/README.md) | Browser-based CLI |
| 5 | [Using an IAM Role with EC2](lab05-iam-role-for-ec2/README.md) | Temporary credentials, least privilege |
| 6 | [Auditing IAM with Credential Reports and Last Accessed Data](lab06-iam-audit-reports/README.md) | Credential report, last accessed data |

### Cost Management

| Lab | Topic | Skills |
|---|---|---|
| 7 | [Setting Up Billing Alerts with AWS Budgets](lab07-aws-budgets/README.md) | Cost alerts |

### Compute

| Lab | Topic | Skills |
|---|---|---|
| 8 | [Launching a Web Server on EC2](lab08-ec2-web-server/README.md) | User data, Apache |
| 9 | [Security Groups and Connecting to EC2](lab09-security-groups-and-ssh/README.md) | Firewall rules, SSH, Instance Connect |
| 10 | [EC2 Placement Groups](lab10-ec2-placement-groups/README.md) | Cluster, spread, partition |
| 11 | [Elastic Network Interfaces (ENI)](lab11-elastic-network-interfaces/README.md) | Failover between instances |
| 12 | [EC2 Hibernate](lab12-ec2-hibernate/README.md) | Encrypted root volume |

### Storage

| Lab | Topic | Skills |
|---|---|---|
| 13 | [EBS Volumes and Snapshots](lab13-ebs-volumes-and-snapshots/README.md) | Backup and restore across zones |
| 14 | [Creating a Custom Amazon Machine Image (AMI)](lab14-amazon-machine-images/README.md) | Hardened, reusable images |
| 15 | [Encrypting an Unencrypted EBS Volume](lab15-ebs-encryption/README.md) | KMS, encrypted snapshots |
| 16 | [Sharing Files with Elastic File System (EFS)](lab16-elastic-file-system/README.md) | Shared storage across zones, NFS rules |

### Load Balancing and Auto Scaling

| Lab | Topic | Skills |
|---|---|---|
| 17 | [Creating an Application Load Balancer (ALB)](lab17-application-load-balancer/README.md) | Target groups, health checks |
| 18 | [Securing an Application Load Balancer](lab18-securing-the-alb/README.md) | Blocking direct access to instances |
| 19 | [Creating a Network Load Balancer (NLB)](lab19-network-load-balancer/README.md) | Layer 4 load balancing |
| 20 | [Creating an Auto Scaling Group](lab20-auto-scaling-groups/README.md) | Launch templates, self-healing |
| 21 | [Auto Scaling Policies](lab21-auto-scaling-policies/README.md) | CloudWatch alarms, load testing |

### Databases and Caching

| Lab | Topic | Skills |
|---|---|---|
| 22 | [Creating an RDS MySQL Database](lab22-rds-mysql/README.md) | Managed MySQL, network access |
| 23 | [Creating an ElastiCache Redis Cluster](lab23-elasticache-redis/README.md) | Redis, encryption, AUTH tokens |

### Amazon S3

| Lab | Topic | Skills |
|---|---|---|
| 24 | [Creating an S3 Bucket](lab24-s3-bucket/README.md) | Object storage, default encryption |
| 25 | [Controlling Access with an S3 Bucket Policy](lab25-s3-bucket-policy/README.md) | Block Public Access, resource policies |
| 26 | [Hosting a Static Website on S3](lab26-s3-static-website/README.md) | Website hosting |
| 27 | [S3 Versioning](lab27-s3-versioning/README.md) | Rollback, delete markers |
| 28 | [S3 Cross-Region Replication](lab28-s3-replication/README.md) | Disaster recovery |
| 29 | [S3 Event Notifications with SQS](lab29-s3-event-notifications/README.md) | SQS, resource policies |
| 30 | [S3 Encryption](lab30-s3-encryption/README.md) | SSE-S3 and SSE-KMS |
| 31 | [S3 Server Access Logs](lab31-s3-access-logs/README.md) | Audit logging |
| 32 | [S3 Presigned URLs](lab32-s3-presigned-urls/README.md) | Temporary access to private files |

---

## Reference

- [AWS concepts](notes/aws-concepts.md): IAM terms, EC2 types and pricing, load balancers, and Aurora

---

## Before You Try These

- Use a personal or sandbox account, never a production one.
- Set up [billing alerts](lab07-aws-budgets/README.md) first. Some resources cost money, including load balancers, RDS, and ElastiCache.
- Delete everything when you finish: instances, volumes, snapshots, load balancers, databases, and buckets.
- Some labs use open settings on purpose to show how something works. The takeaways explain what to change for production.

Account IDs, keys, and other sensitive details are hidden in the screenshots. The AWS Console changes often, so some screens may look different.
