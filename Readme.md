# ServiceTrack: Secure Cloud-Based Customer Support and Field Service Application on AWS

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Region](https://img.shields.io/badge/Region-eu--north--1-blue)
![Architecture](https://img.shields.io/badge/Architecture-Serverless-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

> A secure, scalable, serverless AWS architecture for **ServiceTrack**, the ticketing and field-service platform for **Northwind Facilities Group**.

---

## Table of Contents

1. [Introduction / Overview](#1-introduction--overview)
2. [Business Problems and AWS Solutions](#2-business-problems-and-aws-solutions)
3. [Architecture Overview](#3-architecture-overview)
4. [Deployment Environment](#4-deployment-environment)
5. [Prerequisites](#5-prerequisites)
6. [Repository Structure](#6-repository-structure)
7. [Implementation Guide](#7-implementation-guide)
   - [7.1 Source Control Setup](#71-source-control-setup)
   - [7.2 Networking (VPC)](#72-networking-vpc)
   - [7.3 Frontend Hosting (S3, CloudFront, Route 53, ACM)](#73-frontend-hosting-s3-cloudfront-route-53-acm)
   - [7.4 Authentication (Cognito)](#74-authentication-cognito)
   - [7.5 Database (RDS PostgreSQL)](#75-database-rds-postgresql)
   - [7.6 File Storage (S3)](#76-file-storage-s3)
   - [7.7 Backend API (API Gateway and Lambda)](#77-backend-api-api-gateway-and-lambda)
   - [7.8 Notifications and Background Processing](#78-notifications-and-background-processing)
   - [7.9 Reporting (QuickSight)](#79-reporting-quicksight)
   - [7.10 Security (IAM, KMS, Secrets Manager, WAF)](#710-security-iam-kms-secrets-manager-waf)
   - [7.11 Monitoring and Auditing](#711-monitoring-and-auditing)
   - [7.12 Backup and Disaster Recovery](#712-backup-and-disaster-recovery)
   - [7.13 CI/CD Pipeline](#713-cicd-pipeline)
   - [7.14 Cost Management](#714-cost-management)
8. [User Roles and Access Control](#8-user-roles-and-access-control)
9. [API Endpoints](#9-api-endpoints)
10. [Database Schema](#10-database-schema)
11. [Scalability: Storm and Emergency Scenario](#11-scalability-storm-and-emergency-scenario)
12. [Testing and Validation](#12-testing-and-validation)
13. [Challenges and Lessons Learned](#13-challenges-and-lessons-learned)
14. [Future Recommendations](#14-future-recommendations)
15. [Clean-Up](#15-clean-up)
16. [Author](#16-author)

---

## 1. Introduction / Overview

**Northwind Facilities Group** manages customer service requests through emails, phone calls, and spreadsheets. This causes delayed responses, missed issues, poor visibility for managers, manual weekly reporting, and no way for customers to check ticket status.

**ServiceTrack** solves this by providing a central, secure, cloud-based ticketing platform where:

- **Customers** submit and track tickets through a web portal.
- **Support agents** triage, prioritise, and assign tickets.
- **Field engineers** view assigned jobs on mobile and upload before-and-after evidence.
- **Managers** view dashboards for workload, overdue jobs, and performance.
- **Administrators** manage users, roles, and audit logs.

This project uses a **managed serverless, low-management architecture** on AWS, so there is no single EC2 server running the whole application and capacity scales automatically during busy periods such as storms and emergencies.

### Key Features

- Customer ticket portal with secure login
- Role-based access control (5 roles)
- Secure photo and document upload using S3 pre-signed URLs
- Automated email and internal notifications
- SLA and overdue-ticket escalation
- Manager reporting dashboards
- Full audit trail
- Automated CI/CD and Infrastructure as Code

### AWS Services Used

| Category | Services |
|---|---|
| Frontend | S3, CloudFront, Route 53, ACM |
| API and Compute | API Gateway, Lambda |
| Database | RDS PostgreSQL, RDS Proxy (Multi-AZ) |
| Storage | S3 (versioning, KMS, lifecycle) |
| Identity | Cognito, IAM |
| Messaging | SNS, SES, SQS, EventBridge |
| Reporting | QuickSight |
| Security | KMS, Secrets Manager, WAF, Shield Standard, GuardDuty |
| Monitoring | CloudWatch, X-Ray, CloudTrail, AWS Config |
| Backup | RDS backups, S3 versioning, AWS Backup |
| Cost | AWS Budgets, Cost Explorer |
| DevOps | GitHub Actions or CodePipeline, Terraform/CloudFormation/CDK |

---

## 2. Business Problems and AWS Solutions

| Problem | Explanation | AWS Solution |
|---|---|---|
| Slow ticket handling | Requests managed via email, calls, and spreadsheets | Central ticketing app using API Gateway, Lambda, and RDS PostgreSQL |
| Poor visibility | Managers cannot see open tickets, workload, or history | RDS PostgreSQL and QuickSight dashboards |
| Manual reporting | Weekly reports built by hand | Database views, QuickSight, scheduled exports |
| No customer portal | Customers must call or email for status | Web portal on S3 and CloudFront |
| Inconsistent file storage | Evidence scattered across emails and folders | Encrypted, versioned S3 storage |
| Lack of scalability | Ticket volume can triple in storms | Serverless services (API Gateway, Lambda, S3, SQS, CloudFront) |
| Security and compliance | Customer and site data must be protected | Cognito, IAM, KMS, WAF, CloudTrail, least privilege |
| No audit trail | Need to know who changed what | CloudTrail and application audit records |
| Poor field engineer experience | Engineers need mobile access and uploads | Mobile-friendly web UI with S3 pre-signed uploads |

---

## 3. Architecture Overview

**Request flow:**

```
Users → Route 53 → CloudFront + WAF → S3 (frontend)
      → Cognito (login) → API Gateway → Lambda
      → RDS PostgreSQL (via RDS Proxy) + S3 (uploads)
      → SQS / SNS / SES / EventBridge
      → CloudWatch / X-Ray / CloudTrail → QuickSight (reporting)
```

### Architecture Diagram

> 📸 **SCREENSHOT / DIAGRAM PLACEHOLDER 1: Architecture diagram (draw.io export)**
>
> Save the image as `docs/images/01-architecture-diagram.png`, then replace this block with:
>
> `![ServiceTrack Architecture Diagram](docs/images/01-architecture-diagram.png)`

### How the Layers Connect

1. Users reach the site through a browser; **Route 53** resolves the domain and **ACM** provides HTTPS.
2. **CloudFront** (with **WAF**) serves the static frontend from a private **S3** bucket using Origin Access Control.
3. Users sign in through **Cognito**; the frontend JavaScript stores the JWT token.
4. The frontend calls **API Gateway**, which validates the token with a Cognito authorizer.
5. API Gateway invokes **Lambda** functions that read and write **RDS PostgreSQL** through **RDS Proxy**.
6. Files go directly to **S3** using pre-signed URLs.
7. Background work (emails, escalations) runs through **SQS**, **SNS**, **SES**, and **EventBridge**.
8. **CloudWatch**, **X-Ray**, and **CloudTrail** provide logs, metrics, traces, and audit records.

---

## 4. Deployment Environment

| Setting | Value |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | `eu-north-1` (Europe, Stockholm) |
| AWS Account ID | `447862603891` |
| Environment | Development / Portfolio |
| Availability Zones | `eu-north-1a`, `eu-north-1b` (at least two) |

> **Note on global services:** CloudFront, WAF (for CloudFront), and ACM certificates used by CloudFront must be created in **us-east-1**. Route 53 and IAM are global. All other services are deployed in `eu-north-1`.
>
> **Note:** Confirm that every service you plan to use (for example QuickSight, SES) is available or configured for `eu-north-1` in your account before building.

> 📸 **SCREENSHOT PLACEHOLDER 2: AWS Console showing region `eu-north-1` and account ID**
>
> Save as `docs/images/02-console-region-account.png`. Blur sensitive details (such as email) if needed.

---

## 5. Prerequisites

- An AWS account with administrative access (`447862603891`)
- AWS CLI v2 installed and configured for `eu-north-1`
- Git and a GitHub account
- Node.js (for Lambda functions and frontend tooling)
- Terraform, CloudFormation, or AWS CDK installed (choose one)
- A registered domain name (optional but recommended)

```bash
aws configure set region eu-north-1
aws sts get-caller-identity
```

> 📸 **SCREENSHOT PLACEHOLDER 3: Output of `aws sts get-caller-identity`**
>
> Save as `docs/images/03-sts-caller-identity.png`.

---

## 6. Repository Structure

```
servicetrack-aws-architecture/
├── README.md
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── pages/
│       ├── login.html
│       ├── submit-ticket.html
│       ├── ticket-status.html
│       ├── agent-dashboard.html
│       ├── engineer-jobs.html
│       ├── manager-dashboard.html
│       └── admin.html
├── backend/
│   └── lambda/
│       ├── create-ticket/
│       ├── list-tickets/
│       ├── get-ticket/
│       ├── assign-ticket/
│       ├── update-status/
│       ├── add-comment/
│       ├── generate-upload-url/
│       ├── send-notification/
│       └── manager-summary/
├── infrastructure/
│   ├── cloudformation/ (or terraform/ or cdk/)
│   └── parameters/
├── database/
│   ├── schema.sql
│   └── reporting-views.sql
├── .github/
│   └── workflows/
│       └── deploy.yml
└── docs/
    └── images/
```

---

## 7. Implementation Guide

### 7.1 Source Control Setup

1. Create the repository **`servicetrack-aws-architecture`** on GitHub.
2. Clone it locally and add the folder structure above.
3. Create `main` and `dev` branches.

> 📸 **SCREENSHOT PLACEHOLDER 4: GitHub repository with folder structure**
>
> Save as `docs/images/04-github-repo.png`.

---

### 7.2 Networking (VPC)

Create one VPC across two Availability Zones in `eu-north-1`.

| Component | Purpose |
|---|---|
| Public subnets | NAT Gateway (and future load balancer) |
| Private subnets | RDS, RDS Proxy, Lambda functions needing DB access |
| Internet Gateway | Outbound/inbound for public subnets |
| NAT Gateway | Outbound internet for private resources |
| Security Groups | Allow only Lambda/RDS Proxy to reach RDS |
| Route Tables | Public and private routing |

> 📸 **SCREENSHOT PLACEHOLDER 5: VPC resource map (subnets, route tables, gateways)**
>
> Save as `docs/images/05-vpc-resource-map.png`.

> 📸 **SCREENSHOT PLACEHOLDER 6: Security groups and their inbound rules**
>
> Save as `docs/images/06-security-groups.png`.

---

### 7.3 Frontend Hosting (S3, CloudFront, Route 53, ACM)

1. Create a **private** S3 bucket for frontend files.
2. Upload HTML, CSS, and JavaScript.
3. Request an **ACM certificate** (in `us-east-1` for CloudFront).
4. Create a **CloudFront distribution** with **Origin Access Control (OAC)**.
5. Attach the **WAF** web ACL.
6. Create a **Route 53** record pointing to CloudFront (if using a custom domain).

> 📸 **SCREENSHOT PLACEHOLDER 7: S3 frontend bucket with files uploaded and Block Public Access ON**
>
> Save as `docs/images/07-s3-frontend-bucket.png`.

> 📸 **SCREENSHOT PLACEHOLDER 8: CloudFront distribution settings (origin, OAC, certificate)**
>
> Save as `docs/images/08-cloudfront-distribution.png`.

> 📸 **SCREENSHOT PLACEHOLDER 9: ServiceTrack website loading over HTTPS in the browser**
>
> Save as `docs/images/09-website-live.png`.

> 📸 **SCREENSHOT PLACEHOLDER 10: Route 53 hosted zone and records (if using a custom domain)**
>
> Save as `docs/images/10-route53-records.png`.

---

### 7.4 Authentication (Cognito)

1. Create a **Cognito User Pool** with email sign-in.
2. Create groups: `Customer`, `SupportAgent`, `Engineer`, `Manager`, `Admin`.
3. Enforce **MFA** for Manager and Admin users.
4. Create an app client for the frontend.
5. Attach a **Cognito authorizer** to API Gateway.

> 📸 **SCREENSHOT PLACEHOLDER 11: Cognito User Pool overview**
>
> Save as `docs/images/11-cognito-user-pool.png`.

> 📸 **SCREENSHOT PLACEHOLDER 12: Cognito groups list**
>
> Save as `docs/images/12-cognito-groups.png`.

> 📸 **SCREENSHOT PLACEHOLDER 13: MFA configuration**
>
> Save as `docs/images/13-cognito-mfa.png`.

> 📸 **SCREENSHOT PLACEHOLDER 14: Successful login in the app (token received)**
>
> Save as `docs/images/14-login-success.png`.

---

### 7.5 Database (RDS PostgreSQL)

1. Create a **DB subnet group** using private subnets.
2. Launch **RDS PostgreSQL** with **Multi-AZ**, KMS encryption, and automated backups.
3. Store credentials in **Secrets Manager**.
4. Create an **RDS Proxy** for Lambda connections.
5. Run `database/schema.sql` to create tables.

> 📸 **SCREENSHOT PLACEHOLDER 15: RDS instance showing Multi-AZ, encryption, and private access**
>
> Save as `docs/images/15-rds-instance.png`.

> 📸 **SCREENSHOT PLACEHOLDER 16: RDS Proxy configuration**
>
> Save as `docs/images/16-rds-proxy.png`.

> 📸 **SCREENSHOT PLACEHOLDER 17: Secrets Manager secret (hide the secret value)**
>
> Save as `docs/images/17-secrets-manager.png`.

> 📸 **SCREENSHOT PLACEHOLDER 18: Tables created in the database (output of `\dt`)**
>
> Save as `docs/images/18-database-tables.png`.

---

### 7.6 File Storage (S3)

1. Create an attachments bucket with **Block Public Access**, **KMS encryption**, and **versioning**.
2. Add **lifecycle rules** to move older files to cheaper storage classes and S3 Glacier.
3. Configure **CORS** for browser uploads via pre-signed URLs.

> 📸 **SCREENSHOT PLACEHOLDER 19: Attachments bucket (encryption and versioning enabled)**
>
> Save as `docs/images/19-s3-attachments-bucket.png`.

> 📸 **SCREENSHOT PLACEHOLDER 20: Lifecycle rules**
>
> Save as `docs/images/20-s3-lifecycle.png`.

> 📸 **SCREENSHOT PLACEHOLDER 21: Successful file upload via pre-signed URL**
>
> Save as `docs/images/21-presigned-upload.png`.

---

### 7.7 Backend API (API Gateway and Lambda)

1. Create Lambda functions for each endpoint (see [API Endpoints](#9-api-endpoints)).
2. Attach least-privilege IAM execution roles.
3. Use environment variables for configuration and Secrets Manager for credentials.
4. Create the REST/HTTP API in API Gateway, attach the Cognito authorizer, and enable throttling.
5. Deploy to a stage (for example `dev`).

> 📸 **SCREENSHOT PLACEHOLDER 22: Lambda functions list**
>
> Save as `docs/images/22-lambda-functions.png`.

> 📸 **SCREENSHOT PLACEHOLDER 23: Lambda IAM role and policy (least privilege)**
>
> Save as `docs/images/23-lambda-iam-role.png`.

> 📸 **SCREENSHOT PLACEHOLDER 24: API Gateway routes and Cognito authorizer**
>
> Save as `docs/images/24-api-gateway-routes.png`.

> 📸 **SCREENSHOT PLACEHOLDER 25: API test (Postman, curl, or console) creating a ticket**
>
> Save as `docs/images/25-api-create-ticket-test.png`.

> 📸 **SCREENSHOT PLACEHOLDER 26: Unauthorised request returning 401 (proof auth works)**
>
> Save as `docs/images/26-api-unauthorised-401.png`.

---

### 7.8 Notifications and Background Processing

| Event | Action |
|---|---|
| Customer creates ticket | Notify support team (SNS) |
| Agent assigns ticket | Notify engineer |
| Engineer updates status | Notify customer (SES) and agent |
| Ticket overdue | EventBridge triggers escalation |
| Ticket completed | Send completion email and feedback request |

Configure **SQS dead-letter queues** for failed jobs and **EventBridge scheduled rules** for SLA checks.

> 📸 **SCREENSHOT PLACEHOLDER 27: SQS queue and dead-letter queue**
>
> Save as `docs/images/27-sqs-queues.png`.

> 📸 **SCREENSHOT PLACEHOLDER 28: SNS topic and subscriptions**
>
> Save as `docs/images/28-sns-topic.png`.

> 📸 **SCREENSHOT PLACEHOLDER 29: SES verified identity and sample email received**
>
> Save as `docs/images/29-ses-email.png`.

> 📸 **SCREENSHOT PLACEHOLDER 30: EventBridge scheduled rule for overdue tickets**
>
> Save as `docs/images/30-eventbridge-rule.png`.

---

### 7.9 Reporting (QuickSight)

- **Phase 1:** Connect QuickSight to RDS PostgreSQL using summary views.
- **Phase 2 (future):** Export to S3, prepare with Glue, query with Athena.

Dashboard metrics: tickets opened and closed, average resolution time, tickets by priority, customer, and issue type, engineer workload, overdue tickets, monthly performance.

> 📸 **SCREENSHOT PLACEHOLDER 31: QuickSight data source connection**
>
> Save as `docs/images/31-quicksight-datasource.png`.

> 📸 **SCREENSHOT PLACEHOLDER 32: Manager dashboard**
>
> Save as `docs/images/32-quicksight-dashboard.png`.

---

### 7.10 Security (IAM, KMS, Secrets Manager, WAF)

| Requirement | Design |
|---|---|
| Secure login | Cognito with MFA for privileged users |
| Role-based access | Cognito groups and API authorisation |
| Encryption in transit | HTTPS with ACM |
| Encryption at rest | KMS for RDS, S3, logs, backups |
| Secrets | Secrets Manager |
| Web protection | WAF and Shield Standard |
| Audit | CloudTrail and application audit table |
| Least privilege | Scoped IAM roles |
| Database protection | Private subnets only |
| File protection | Private buckets and pre-signed URLs |

> 📸 **SCREENSHOT PLACEHOLDER 33: KMS customer-managed key**
>
> Save as `docs/images/33-kms-key.png`.

> 📸 **SCREENSHOT PLACEHOLDER 34: WAF web ACL and rules**
>
> Save as `docs/images/34-waf-web-acl.png`.

> 📸 **SCREENSHOT PLACEHOLDER 35: GuardDuty enabled**
>
> Save as `docs/images/35-guardduty.png`.

---

### 7.11 Monitoring and Auditing

**Monitor:** API Gateway requests and 4XX/5XX errors, Lambda errors/duration/throttles, RDS CPU/connections/storage, SQS queue depth, CloudFront errors, monthly spend.

**Alarms:** API 5XX spike, Lambda error rate, Lambda near timeout, RDS high CPU, RDS low storage, stuck SQS messages, budget limit reached.

> 📸 **SCREENSHOT PLACEHOLDER 36: CloudWatch dashboard**
>
> Save as `docs/images/36-cloudwatch-dashboard.png`.

> 📸 **SCREENSHOT PLACEHOLDER 37: CloudWatch alarms list**
>
> Save as `docs/images/37-cloudwatch-alarms.png`.

> 📸 **SCREENSHOT PLACEHOLDER 38: X-Ray trace map**
>
> Save as `docs/images/38-xray-trace-map.png`.

> 📸 **SCREENSHOT PLACEHOLDER 39: CloudTrail event history / trail configuration**
>
> Save as `docs/images/39-cloudtrail.png`.

> 📸 **SCREENSHOT PLACEHOLDER 40: AWS Config recorder / compliance view**
>
> Save as `docs/images/40-aws-config.png`.

---

### 7.12 Backup and Disaster Recovery

1. Enable RDS automated backups and point-in-time recovery.
2. Use Multi-AZ RDS for high availability.
3. Enable S3 versioning.
4. Use AWS Backup for central backup plans.
5. Keep all infrastructure templates in source control.

> 📸 **SCREENSHOT PLACEHOLDER 41: AWS Backup plan or RDS backup settings**
>
> Save as `docs/images/41-backup-plan.png`.

---

### 7.13 CI/CD Pipeline

Pipeline steps (GitHub Actions or CodePipeline + CodeBuild):

1. Pull code from the repository
2. Run basic tests
3. Deploy infrastructure (Terraform/CloudFormation/CDK)
4. Deploy Lambda functions
5. Upload frontend files to S3
6. Invalidate CloudFront cache
7. Confirm deployment

> 📸 **SCREENSHOT PLACEHOLDER 42: Pipeline workflow file in the repo**
>
> Save as `docs/images/42-pipeline-file.png`.

> 📸 **SCREENSHOT PLACEHOLDER 43: Successful pipeline run (all steps green)**
>
> Save as `docs/images/43-pipeline-success.png`.

---

### 7.14 Cost Management

- Use Lambda instead of EC2 for APIs
- S3 and CloudFront for low-cost hosting
- S3 lifecycle policies for old files
- Right-size RDS for a mid-sized company
- AWS Budgets and CloudWatch billing alarms
- Avoid EKS/Kubernetes unless there is a strong container need

> 📸 **SCREENSHOT PLACEHOLDER 44: AWS Budgets monthly alert**
>
> Save as `docs/images/44-aws-budgets.png`.

---

## 8. User Roles and Access Control

| Role | Permissions |
|---|---|
| **Customer** | Create tickets, view own tickets, upload files, add comments, receive notifications |
| **Support Agent** | View incoming tickets, assign tickets, change priority, add internal notes, update customers |
| **Field Engineer** | View assigned jobs, update status, add notes, upload evidence, mark complete or blocked |
| **Manager** | View dashboards, team workload, overdue tickets, and reports |
| **System Administrator** | Manage users, roles, categories, audit logs, and system settings |

---

## 9. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/tickets` | Create a new ticket |
| `GET` | `/tickets` | List tickets based on user role |
| `GET` | `/tickets/{ticketId}` | View one ticket |
| `PATCH` | `/tickets/{ticketId}/assign` | Assign ticket to an engineer |
| `PATCH` | `/tickets/{ticketId}/status` | Update ticket status |
| `POST` | `/tickets/{ticketId}/comments` | Add customer, engineer, or internal notes |
| `POST` | `/tickets/{ticketId}/upload-url` | Generate S3 pre-signed upload URL |
| `GET` | `/reports/summary` | Summary data for manager dashboards |

---

## 10. Database Schema

| Table | Key Columns |
|---|---|
| **Users** | user_id, name, email, role, customer_id, created_at |
| **Customers** | customer_id, company_name, contact_email, phone, address |
| **Sites** | site_id, customer_id, site_name, address, access_notes |
| **Tickets** | ticket_id, customer_id, site_id, issue_type, priority, status, description, assigned_engineer_id, created_at, updated_at, due_at, closed_at |
| **TicketComments** | comment_id, ticket_id, user_id, comment_text, is_internal, created_at |
| **Attachments** | attachment_id, ticket_id, s3_object_key, file_type, uploaded_by, uploaded_at |
| **AuditLogs** | audit_id, user_id, action, resource_type, resource_id, timestamp |

> 📸 **SCREENSHOT / DIAGRAM PLACEHOLDER 45: Entity Relationship Diagram (ERD)**
>
> Save as `docs/images/45-database-erd.png`.

---

## 11. Scalability: Storm and Emergency Scenario

If ticket volume triples during extreme weather:

1. CloudFront continues serving the frontend.
2. API Gateway handles the increased traffic.
3. Lambda scales automatically.
4. SQS buffers background work.
5. RDS handles structured writes (via RDS Proxy).
6. CloudWatch alarms notify admins at thresholds.
7. Further scaling (read replicas, larger instance) can be added if needed.

| Layer | Scaling Approach |
|---|---|
| Frontend | S3 and CloudFront scale automatically |
| API | API Gateway scales automatically |
| Compute | Lambda scales with requests |
| Background jobs | SQS absorbs spikes |
| Database | Vertical scaling, read replicas |
| File storage | S3 scales automatically |
| Notifications | SNS/SQS handle high volume |

---

## 12. Testing and Validation

| Test | Expected Result | Status |
|---|---|---|
| Customer logs in | JWT token issued | ☐ |
| Customer creates ticket | Ticket stored in RDS | ☐ |
| Unauthenticated API call | 401 Unauthorised | ☐ |
| Customer views another customer's ticket | Access denied | ☐ |
| Engineer uploads photo | File stored in S3 | ☐ |
| Direct S3 URL access | Access denied | ☐ |
| Ticket assigned | Engineer notified | ☐ |
| Overdue ticket | Escalation triggered | ☐ |
| Lambda error | CloudWatch alarm fires | ☐ |
| Pipeline run | Deploys successfully | ☐ |

> 📸 **SCREENSHOT PLACEHOLDER 46: Evidence of key tests passing (access denied on direct S3, 401, notification received)**
>
> Save as `docs/images/46-test-evidence.png`.

---

## 13. Challenges and Lessons Learned

> ✍️ **Fill this in as you build.** Suggested prompts:
>
> - What errors did you hit (permissions, VPC connectivity, CORS, Lambda timeouts)?
> - How did you fix them?
> - What would you do differently?
> - Which Well-Architected pillars did you learn the most about?

---

## 14. Future Recommendations

### Reliability and Performance
- Add **RDS read replicas** for reporting to reduce load on the primary database.
- Consider **Aurora Serverless v2 (PostgreSQL)** for variable workloads.
- Add **API caching** at API Gateway or CloudFront for frequently read data.
- Add a **disaster recovery region** with cross-region backups and replicated S3 data.

### Security and Compliance
- Enable **AWS Security Hub** and **Amazon Inspector** for continuous findings.
- Add **AWS Config conformance packs** and automated remediation.
- Use **Amazon Macie** to detect sensitive data in uploaded files.
- Introduce **AWS Organizations** with separate dev, test, and prod accounts and Service Control Policies.
- Rotate secrets automatically with Secrets Manager.
- Add **virus/malware scanning** of uploaded files (for example, GuardDuty Malware Protection for S3).

### Features
- Add **real-time updates** with AWS AppSync or API Gateway WebSockets.
- Build a **native or PWA mobile app** with offline support for field engineers.
- Add **SMS and push notifications** (SNS or Pinpoint-style integrations).
- Add **geolocation and scheduling** for engineer dispatch and route planning.
- Add **AI features**: automatic ticket categorisation and priority prediction (Amazon Bedrock or Comprehend), and Amazon Textract for completion forms.
- Add **customer satisfaction surveys** and SLA breach reporting.

### Analytics
- Move to an analytics pipeline: **RDS → S3 → Glue → Athena → QuickSight**.
- Add predictive reporting for storm-season demand.

### DevOps and Operations
- Use **multi-environment pipelines** (dev, staging, prod) with manual approval gates.
- Add automated **unit, integration, and security tests** (for example, `cfn-lint`, `tfsec`, Checkov) to CI/CD.
- Adopt **blue/green or canary deployments** for Lambda using aliases and CodeDeploy.
- Add **synthetic monitoring** with CloudWatch Synthetics.

### Cost Optimisation
- Review usage with **Cost Explorer** and apply **Savings Plans / Reserved Instances** for steady RDS usage.
- Use **cost allocation tags** across all resources.
- Schedule non-production resources to stop outside working hours.
- Replace NAT Gateway with **VPC endpoints** where possible to cut data transfer cost.

### Well-Architected Review
- Run a formal **AWS Well-Architected Tool** review across all six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimisation, and Sustainability.

---

## 15. Clean-Up

To avoid ongoing charges after the project:

1. Delete the CloudFormation/Terraform stacks (`terraform destroy` or delete the stack).
2. Empty and delete S3 buckets (frontend, attachments, logs).
3. Delete RDS instances and snapshots, and the RDS Proxy.
4. Delete the NAT Gateway and release Elastic IPs.
5. Delete the CloudFront distribution, WAF web ACL, and Route 53 records.
6. Delete Cognito user pool, Lambda functions, API Gateway, SQS/SNS topics, and EventBridge rules.
7. Cancel the QuickSight subscription.
8. Verify in **Cost Explorer** that charges have stopped.

---

## 16. Author

**Emeka Hyginus**
AWS Cloud Engineer (Apprentice)

- GitHub: [your-github-username](https://github.com/your-github-username)
- LinkedIn: [your-linkedin-url](https://www.linkedin.com/)

---

*Built as part of the Cloud Architecture Apprentice Project for Northwind Facilities Group.*
