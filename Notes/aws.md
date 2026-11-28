# AWS — Core Concepts

> AWS is organized globally into Regions, Availability Zones, data centers, and edge locations.

## 1. AWS Global Infrastructure

### Region

- A Region is a geographic area containing multiple isolated locations.
- AWS services are deployed within Regions.

### Availability Zone

- An Availability Zone (AZ) is located inside a Region.
- It contains one or more data centers.
- AZs provide backup and redundancy.
- Design applications across multiple AZs for availability and fault tolerance.

### Data Center

- A data center is a physical facility that contains AWS infrastructure.

### Edge Location

- An edge location is a point of presence.
- It is used to deliver content with lower latency.
- Edge locations place AWS services closer to users.

---

## 2. IAM — Identity and Access Management

> IAM creates and manages users, groups, permissions, passwords, MFA, and roles. It is a global service and operates at the AWS account level.

### AWS Account and IAM Users

- An AWS account can contain multiple IAM users.
- A user can sign in using:
  - Username
  - Password
  - AWS account number
- AWS account access can be managed through:
  - AWS Management Console
  - AWS CLI
  - AWS SDK

### IAM Groups

- Users can be organized into groups.
- A user inherits the permissions assigned to every group to which they belong.
- If a user belongs to two groups, they inherit permissions from both groups.

### IAM Policies

Policies define permissions. A policy determines:

- Whether an action is allowed or denied
- Which AWS resources are affected
- Who or what the statement applies to

#### General Policy Structure

```json
{
  "Version": "",
  "Id": "",
  "Statement": [
    {
      "Sid": "1",
      "Effect": "Allow",
      "Principal": {},
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "which bucket",
        "*"
      ]
    }
  ]
}
```

> **Note:** The original capitalization and exact syntax require AWS IAM syntax verification.

#### Key Policy Components

- **Version:** The policy language version.
- **Id:** An optional policy identifier.
- **Statement:** One or more permission statements.
- **Sid:** An optional statement identifier.
- **Effect:** Specifies `Allow` or `Deny`.
- **Principal:** Identifies who or what is allowed or denied access.
- **Action:** The AWS operations that are permitted or denied.
- **Resource:** The AWS resources affected by the statement.
  - A specific bucket or resource can be named.
  - `*` means all resources, where permitted by the policy.

### Explicit Deny

- An explicit deny always overrides an allow.
- If a user receives:
  - `Allow` for Amazon S3 from one group
  - `Deny` for Amazon S3 from another group
- The user cannot access Amazon S3.

### Password Policy

An IAM password policy can enforce requirements such as:

- Strong passwords
- Password reuse prevention
- MFA requirements

### MFA

- MFA—Multi-Factor Authentication—adds another authentication factor.
- It improves account and user security.

### ARN

- ARN means Amazon Resource Name.
- Every ARN uniquely identifies an AWS resource.
- ARNs operate at the AWS level.

---

## 3. AWS Access Methods

### AWS Management Console

- A web-based graphical user interface.
- Used to manage AWS resources through a browser.

### AWS CLI

- The Command Line Interface provides command-line access to AWS.
- A CLI user requires:
  - Access Key
  - Secret Access Key
- The access key and secret access key function similarly to a username and password for CLI authentication.

### AWS SDK

- The Software Development Kit allows AWS access from application code.
- Applications can use access keys to make AWS API calls.

---

## 4. IAM Roles

- IAM roles are created for AWS services.
- Roles allow one service to perform operations on behalf of another service.
- For example, an EC2 instance can use a role to place objects in Amazon S3.
- A role contains or is associated with a policy.
- Unlike a regular IAM user, a role is intended for temporary use by a service or trusted entity.

---

## 5. Quick Review

- A Region contains Availability Zones.
- An Availability Zone contains data centers.
- Edge locations reduce latency.
- IAM is global and account-level.
- IAM users can belong to multiple groups.
- Users inherit permissions from every group they belong to.
- Explicit deny always wins over allow.
- Policies contain `Effect`, `Action`, `Resource`, and often `Principal`.
- AWS access methods include the console, CLI, and SDK.
- Access keys authenticate CLI and SDK usage.
- IAM roles enable AWS services to access AWS resources.