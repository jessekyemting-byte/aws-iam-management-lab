# Principle of Least Privilege

## Definition
The Principle of Least Privilege states that every user,
system, and process should have access to only the minimum
resources and permissions required to perform their specific
job function — and nothing more.

---

## Why It Matters

### 1. Limits the Blast Radius of Mistakes
When a developer with ReadOnlyAccess makes an error, the
worst outcome is a failed read — not accidentally deleting
a production database or terminating running EC2 instances.

### 2. Reduces the Attack Surface
If credentials are stolen, an attacker can only do what that
user can do. A stolen ReadOnlyAccess credential is far less
damaging than a stolen AdministratorAccess credential.

### 3. Supports Compliance and Auditing
Regulations like PCI DSS, HIPAA, SOC 2, and ISO 27001 all
require demonstrable access controls. Least privilege is
often explicitly mandated.

### 4. Prevents Privilege Escalation
Without least privilege, a lower-level user might have
permissions that allow them to escalate their own access,
for example by attaching policies to their own user account.

---

## How It Was Applied in This Lab

| Group | Policy | Reason |
|-------------|------------------|--------|
| Developers | ReadOnlyAccess | Can inspect infrastructure without modifying it |
| Administrators | AdministratorAccess | Needs full access to manage the AWS account |

---

## What ReadOnlyAccess Allows vs Blocks

| Allowed | Blocked |
|---------|---------|
| ec2:Describe* — view instances | ec2:RunInstances — launch VMs |
| s3:GetObject — download files | s3:DeleteObject — delete files |
| iam:GetUser — view users | iam:CreateUser — create users |
| rds:DescribeDBInstances — view databases | rds:DeleteDBInstance — delete databases |

---

## Common Violations to Avoid

| Mistake | Why It Is Dangerous | Fix |
|---------|-------------------|-----|
| Using root for daily work | Root cannot be restricted by IAM policies | Create an IAM user for daily tasks |
| Giving developers AdministratorAccess | Risk of accidental or malicious changes | Use ReadOnlyAccess or custom policies |
| Sharing IAM users between people | Destroys auditability | One IAM user per person |
| Never reviewing permissions | Old access accumulates over time | Conduct quarterly access reviews |

---

## Least Privilege Maturity Model

### Level 1 — Broad Managed Policies (This Lab)
Developers get ReadOnlyAccess across all services.
Simple to set up, suitable for learning environments.

### Level 2 — Service-Scoped Policies
Developers only get access to services relevant to their work,
for example EC2, S3, and CloudWatch only.

### Level 3 — Resource-Scoped Policies
Developers can only access specific resources, for example
only the dev S3 bucket, not the production bucket.

### Level 4 — Attribute-Based Access Control
Permissions are dynamically determined by tags. A user tagged
Team=Backend can only access resources with matching tags.

---

## AWS Tools That Support Least Privilege

| Tool | Purpose |
|------|---------|
| IAM Access Analyzer | Identifies unused permissions |
| AWS CloudTrail | Logs every API call for auditing |
| IAM Policy Simulator | Tests permissions before applying |
| AWS Config | Monitors configuration changes |
| Security Hub | Aggregates security findings |

---

## Summary
Least privilege is not a one-time configuration — it is an
ongoing practice. This lab demonstrates the foundation:
developers get read-only access, administrators get full
access, and MFA is enforced for added security.

Every identity should have exactly the access it needs.
No more, no less.
