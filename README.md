# University Event Registration on AWS

**Kristen Eagar · USF Muma College of Business · ISM 4263**

An architecture review for a hypothetical university registration service. The original scenario placed the web application, database, and backups on one public EC2 instance. This proposal separates those responsibilities and sets out how to verify availability, access controls, and recovery before rollout.

Open [the portfolio case study](aws-registration-case-study.html) in a browser for the architecture diagram and design walkthrough.

## Design requirements

| Requirement | Design assumption or target |
|---|---|
| Peak registration demand | Up to 1,000 concurrent users |
| Workload | Approximately 40 active events and 10,000 registration records |
| Recovery time objective (RTO) | Restore service within four hours |
| Recovery point objective (RPO) | Lose no more than 24 hours of data |

These were scenario requirements. The architecture is conceptual, and deployment, load, and recovery testing are pending.

## Proposed architecture

```mermaid
flowchart TD
    U["Students"] -->|"HTTPS 443"| ALB["Public Application Load Balancer · two AZs"]
    subgraph APP["EC2 Auto Scaling · minimum two instances"]
        A["AZ A · private app subnet"]
        B["AZ B · private app subnet"]
    end
    ALB -->|"Application port"| A
    ALB -->|"Application port"| B
    A -->|"MySQL 3306"| DB["Private RDS MySQL · Single-AZ"]
    B -->|"MySQL 3306"| DB
    DB -.-> BK["Automated backups and point-in-time restore"]
```

The design uses one VPC in **us-east-1**. Keep application sessions independent of individual EC2 instances so either healthy target can serve a request. Use a private RDS subnet group across two zones with one active database instance. Enable encryption in transit and at rest. Give administrators individual IAM Identity Center access with MFA and least privilege. Record administrative API activity in CloudTrail. For private instance management, design Systems Manager Session Manager access and its network prerequisites before rollout.

## Key design decisions

| Decision | Rationale and tradeoff |
|---|---|
| Scheduled and demand-based application scaling | Pre-scale for known registration windows. Use CloudWatch to watch target health, latency, database connections, and application-level registration failures. Benchmark the database before setting maximum app capacity. |
| Single-AZ RDS MySQL for the first phase | Contains initial cost while retaining database availability risk. A database outage can interrupt registration even while both application zones are healthy. Revisit Multi-AZ if measured recovery or business impact warrants it. |
| Transactions and constraints for final-seat contention | Make seat allocation atomic and enforce one registration per student and event. Test concurrent requests and retries for the last seat to verify the design. |
| Point-in-time restore with a documented cutover | Restore into a new RDS instance, verify database access and registration records, redirect the application to the restored endpoint, then confirm a successful registration. Measure until service works end to end. |

## Proposed validation

| Scenario | Evidence to capture |
|---|---|
| Peak traffic | Successful registration rate, p95 latency, healthy target count and database connections during a representative 1,000-client test |
| Unhealthy EC2 target | Traffic continues through a healthy target, registration retries do not duplicate entries, and Auto Scaling replaces the instance |
| Concurrent final-seat requests | Exactly one new registration when only one seat is available |
| Database restore drill | Time to resume registration and gap between the incident and latest recovered valid transaction, compared with the 4-hour RTO and 24-hour RPO |
| Network and administrator access | Only the intended load balancer, application and database paths are reachable. Administrative sessions and sample API changes can be attributed to individual identities. |

## Sources

- [AWS RDS DB instances in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
- [AWS RDS point-in-time restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
