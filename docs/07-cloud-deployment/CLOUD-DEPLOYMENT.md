# Deliverable 7 — Cloud Deployment (AWS)

HabitLoop is deployed to **AWS, region `ap-southeast-2` (Sydney)**. This document lists every
service used, its critical configuration, and the console screenshots that evidence it.

> Screenshots live in [`screenshots/`](./screenshots), one folder per service.

---

## 1. Deployment steps (how the system was deployed)

1. **Container images** – each Spring Boot service was built for `linux/amd64` with its
   multi-stage `Dockerfile` and pushed to its own Amazon ECR repository with an immutable tag.
2. **Network & data** – VPC (2 AZs, public / private application / isolated data subnets),
   RDS PostgreSQL in the isolated subnets, DynamoDB table `habitloop-analytics`, secrets in
   Secrets Manager. The relational schema (`backend/db/init.sql`) is applied once by a
   one-off Fargate task inside the VPC.
3. **Compute** – one ECS Fargate service per microservice in the private subnets, registered with
   the ALB target groups and with Cloud Map (`habitloop.internal`) for service-to-service calls.
4. **Event pipeline** – the Normalizer Lambda (`integration-normalizer-lambda` jar, Java 21) is
   deployed into the VPC; an EventBridge rule on bus `habitloop-events` targets it, with SQS
   dead-letter queues for failures.
5. **Frontend** – the SvelteKit static build is uploaded to the private S3 bucket and served via
   CloudFront.
6. **Monitoring** – CloudWatch log groups, dashboard `HabitLoop-Demo`, alarms → SNS email topic.

---

## 2. Services and critical configuration

### 2.1 Amazon VPC — networking
- CIDR `10.20.0.0/16`, 2 AZs; 2 public `/24`, 2 private application `/20`, 2 isolated data `/24` subnets.
- Internet Gateway for public subnets; 1 NAT Gateway for private egress; data subnets have no internet route.
- Security groups per component (ALB, each service, Lambda, schema-init task, database) — no "allow all" outbound.
- Details: [Network Architecture](../06-network-architecture/README.md).

| Screenshot | File |
|---|---|
| VPC resource map (6 subnets in 2 AZs, route tables, IGW, NAT) | ![](./screenshots/01-vpc/01-vpc-resource-map.png) |
| NAT Gateway (available, in public subnet 1) | ![](./screenshots/01-vpc/04-nat-gateway.png) |
| Internet Gateway (attached to the VPC) | ![](./screenshots/01-vpc/05-internet-gateway.png) |

**Subnets** — CIDR, AZ and route table of each subnet:

| Tier | `ap-southeast-2a` | `ap-southeast-2b` |
|---|---|---|
| Public `/24` | ![](./screenshots/01-vpc/02-subnets/05-public-subnet-1.png) | ![](./screenshots/01-vpc/02-subnets/06-public-subnet-2.png) |
| Private application `/20` | ![](./screenshots/01-vpc/02-subnets/01-application-subnet-1.png) | ![](./screenshots/01-vpc/02-subnets/02-application-subnet-2.png) |
| Isolated data `/24` | ![](./screenshots/01-vpc/02-subnets/03-data-subnet-1.png) | ![](./screenshots/01-vpc/02-subnets/04-data-subnet-2.png) |

**Route tables** — one per subnet:

| Tier | `ap-southeast-2a` | `ap-southeast-2b` |
|---|---|---|
| Public (`0.0.0.0/0 → igw-…`) | ![](./screenshots/01-vpc/03-route-tables/01-public-route-table-1.png) | ![](./screenshots/01-vpc/03-route-tables/02-public-route-table-2.png) |
| Private application (`0.0.0.0/0 → nat-…`) | ![](./screenshots/01-vpc/03-route-tables/05-app-route-table-1.png) | ![](./screenshots/01-vpc/03-route-tables/06-app-route-table-2.png) |
| Isolated data (local route only) | ![](./screenshots/01-vpc/03-route-tables/03-data-route-table-1.png) | ![](./screenshots/01-vpc/03-route-tables/04-data-route-table-2.png) |

**Security groups** — inbound rules, outbound rules and attached resources:

| Security group | Inbound rules | Outbound rules | Related resources |
|---|---|---|---|
| Integration service | ![](./screenshots/01-vpc/06-security-groups/01-integration-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/01-integration-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/01-integration-service-sg/03-related-resources.png) |
| User service | ![](./screenshots/01-vpc/06-security-groups/02-user-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/02-user-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/02-user-service-sg/03-related-resources.png) |
| Challenge service | ![](./screenshots/01-vpc/06-security-groups/03-challenge-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/03-challenge-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/03-challenge-service-sg/03-related-resources.png) |
| Recommendation service | ![](./screenshots/01-vpc/06-security-groups/04-recommendation-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/04-recommendation-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/04-recommendation-service-sg/03-related-resources.png) |
| Analytics service | ![](./screenshots/01-vpc/06-security-groups/05-analytics-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/05-analytics-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/05-analytics-service-sg/03-related-resources.png) |
| Schema-init task (no inbound) | ![](./screenshots/01-vpc/06-security-groups/06-schema-init-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/06-schema-init-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/06-schema-init-sg/03-related-resources.png) |
| ALB (HTTP 80 from the internet) | ![](./screenshots/01-vpc/06-security-groups/07-alb-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/07-alb-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/07-alb-sg/03-related-resources.png) |
| Normalizer Lambda (no inbound) | ![](./screenshots/01-vpc/06-security-groups/08-normalizer-lambda-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/08-normalizer-lambda-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/08-normalizer-lambda-sg/03-related-resources.png) |
| Database (5432 only from the 4 database-backed services + schema-init; no outbound) | ![](./screenshots/01-vpc/06-security-groups/09-db-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/09-db-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/09-db-sg/03-related-resources.png) |
| Activity service | ![](./screenshots/01-vpc/06-security-groups/10-activity-service-sg/01-inbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/10-activity-service-sg/02-outbound-rules.png) | ![](./screenshots/01-vpc/06-security-groups/10-activity-service-sg/03-related-resources.png) |

### 2.2 Amazon ECR — container registry
- 6 repositories `habitloop/<service>-service`, **immutable tags**, **scan on push**,
  lifecycle policy keeps the last 5 images.

| Screenshot | File |
|---|---|
| Repositories list (6 `habitloop/*` repos, immutable tags) | ![](./screenshots/02-ecr/01-repositories.png) |
| Image scan results (`habitloop/user-service`) | ![](./screenshots/02-ecr/02-image-scan.png) |

### 2.3 Amazon ECS on AWS Fargate — microservices
- 1 cluster, 6 services (user, activity, challenge, integration, analytics, recommendation).
- Task size 0.25 vCPU / 512 MiB, desired count 1, auto scaling 1 → 2 tasks at 70 % CPU.
- Private subnets, no public IP, deployment circuit breaker with automatic rollback,
  health-check grace period 180 s, container logs to CloudWatch `/habitloop/<service>`.
- Secrets (DB credentials, JWT key, internal key) injected from Secrets Manager; separate IAM
  task role and execution role per service.

| Screenshot | File |
|---|---|
| Cluster – services tab (6 services, 1/1 tasks running) | ![](./screenshots/03-ecs/01-cluster-services.png) |
| Service deployments (rolling update, circuit breaker on) | ![](./screenshots/03-ecs/02-service-details.png) |
| Task definition (0.25 vCPU / 512 MiB, image, environment) | ![](./screenshots/03-ecs/03-task-definition.png) |
| Auto scaling policy (1–2 tasks, target 70 % CPU) | ![](./screenshots/03-ecs/04-auto-scaling.png) |
| Cloud Map namespace `habitloop.internal` | ![](./screenshots/03-ecs/05-cloud-map.png) |

### 2.4 Elastic Load Balancing — Application Load Balancer
- Internet-facing ALB in the public subnets, listener HTTP :80, default action fixed 404.
- Path-based rules → 6 target groups (IP targets), health check `/actuator/health`.

| Path pattern | Target group |
|---|---|
| `/api/auth*`, `/api/users*` | user-service |
| `/api/habits*`, `/api/activities*` | activity-service |
| `/api/communities*`, `/api/challenges*`, `/api/invites*` | challenge-service |
| `/api/integrations*` | integration-service |
| `/api/analytics*` | analytics-service |
| `/api/recommendations*` | recommendation-service |

| Screenshot | File |
|---|---|
| Listener rules (6 path rules + default 404) | ![](./screenshots/04-alb/01-listener-rules.png) |
| Target group – healthy target | ![](./screenshots/04-alb/02-target-health.png) |
| Resource map (listener → rules → 6 target groups → 6 healthy targets) | ![](./screenshots/04-alb/03-resource-map.png) |

### 2.5 Amazon RDS for PostgreSQL — relational data
- PostgreSQL 16, `db.t4g.micro`, 20 GB gp2, **storage encrypted**, **not publicly accessible**,
  isolated data subnets, TLS required (`sslmode=require`). Automated backups are disabled for
  this short-lived demo (enable 7+ days retention and Multi-AZ for production).
- One schema per service (`user_service`, `activity_service`, `challenge_service`, `integration_service`).
- Master credentials generated and stored in Secrets Manager.

| Screenshot | File |
|---|---|
| Database summary + configuration (engine, class, status, encryption, storage) | ![](./screenshots/05-rds/01-database-summary.png) |
| Connectivity & security (security group rules) | ![](./screenshots/05-rds/02-connectivity.png) |

### 2.6 Amazon DynamoDB — analytics store
- Table `habitloop-analytics`, partition key `pk`, sort key `sk`, **on-demand** capacity,
  encryption at rest. Items: logs, per-day counts + completion hours, streaks, user cohorts.

| Screenshot | File |
|---|---|
| Table overview (keys, capacity mode) | ![](./screenshots/06-dynamodb/01-table-overview.png) |
| Explore items (sample analytics items) | ![](./screenshots/06-dynamodb/02-items.png) |

### 2.7 Amazon EventBridge, AWS Lambda and Amazon SQS — partner event pipeline
- Custom bus `habitloop-events`; rule matches `source = habitloop.integration`,
  `detail-type = PartnerEventReceived`.
- Target: Lambda **Integration Normalizer** (Java 21, 512 MB, 30 s timeout, in VPC), retry
  attempts 2, max event age 1 h.
- SQS dead-letter queues: EventBridge delivery DLQ and Lambda failure DLQ (14-day retention).

| Screenshot | File |
|---|---|
| Event bus + rule (event pattern) | ![](./screenshots/07-eventbridge-lambda/01-eventbridge-rule.png) |
| Rule target with retry policy & DLQ | ![](./screenshots/07-eventbridge-lambda/02-rule-target.png) |
| Lambda configuration (memory, timeout, EventBridge trigger, SQS destination) | ![](./screenshots/07-eventbridge-lambda/03-lambda-config.png) |
| Lambda logs after a wearable event | ![](./screenshots/07-eventbridge-lambda/04-lambda-logs.png) |
| SQS dead-letter queues (2 queues, 0 messages) | ![](./screenshots/07-eventbridge-lambda/05-sqs.png) |
| EventBridge delivery DLQ – details and access policy | ![](./screenshots/07-eventbridge-lambda/06-sqs-details.png) |

### 2.8 Amazon S3 and Amazon CloudFront — frontend hosting
- S3 bucket: **Block all public access**, SSE-S3 encryption, TLS-only bucket policy, readable
  only by CloudFront via **Origin Access Control**.
- CloudFront: default behaviour → S3 (redirect HTTP → HTTPS, SPA rewrite function);
  behaviour `api/*` → ALB, caching disabled, all methods, all viewer headers except `Host`.

| Screenshot | File |
|---|---|
| S3 bucket – objects (SPA build) | ![](./screenshots/08-s3-cloudfront/01-s3-overview.png) |
| S3 bucket – permissions (public access blocked, CloudFront-only policy) | ![](./screenshots/08-s3-cloudfront/02-s3-permissions.png) |
| CloudFront distribution – origins (S3 + ALB) | ![](./screenshots/08-s3-cloudfront/03-cloudfront-origins.png) |
| CloudFront behaviours (`api/*` + default) | ![](./screenshots/08-s3-cloudfront/04-cloudfront-behaviors.png) |
| Application running in browser via CloudFront URL | ![](./screenshots/08-s3-cloudfront/05-app-live.png) |

### 2.9 AWS Secrets Manager and IAM — security
- Secrets: database credentials, JWT signing secret, internal service key.
- Each ECS service has its own **task role** (e.g. only analytics can access DynamoDB, only
  integration can `PutEvents`) and **execution role** (pull image, read its secrets, write logs).

| Screenshot | File |
|---|---|
| Secrets list | ![](./screenshots/09-secrets-iam/01-secrets.png) |
| Analytics task role policy (DynamoDB on `habitloop-analytics` only) | ![](./screenshots/09-secrets-iam/02-iam-role-policy.png) |

### 2.10 Amazon CloudWatch and Amazon SNS — monitoring
- Log groups `/habitloop/<service>` (1-week retention).
- Dashboard **HabitLoop-Demo**: API requests & 5xx, ECS CPU, PostgreSQL CPU/connections/free
  storage, unhealthy targets, Normalizer errors/throttles, DLQ messages.
- Alarms: ALB 5xx, unhealthy targets, service CPU ≥ 80 %, RDS CPU / connections / free storage,
  Lambda errors / throttles, EventBridge failed invocations, DLQ messages → SNS email topic.

| Screenshot | File |
|---|---|
| Dashboard | ![](./screenshots/10-cloudwatch/01-dashboard.png) |
| Alarms list | ![](./screenshots/10-cloudwatch/02-alarms.png) |
| Service log group `/habitloop/activity` (1-week retention) | ![](./screenshots/10-cloudwatch/03-logs.png) |
| SNS topic + confirmed subscription | ![](./screenshots/10-cloudwatch/04-sns.png) |
