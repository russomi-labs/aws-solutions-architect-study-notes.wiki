## Multi-Account Management

- Most large organizations will have multiple accounts
- Segregation of duties, cost allocation, and increased agility
- Need methods to properly manage and maintain them

## When should you use multiple accounts?

- Do you require administrative isolation between workloads?
- Do you require limited visibility and recoverability of workloads?
- Do you require isolation to minimize "blast radius"?
- Do you require strong isolation of recovery and/or auditing data?

## AWS Tools for Account Management

- AWS Organizations
- Service Control Policies
- Tagging
- Resource Groups
- Consolidated Billing

## Account Structure Patterns

- Identity Account Structure
  - Manage all user accounts in one location
  - Users trust relationship from IAM roles in sub-accounts to Identity Account to grant temporary access
  - Variations include by Business Unit, Deployment Environment, Geography
- Logging Account Structure
  - Centralized Logging repository
  - Can be secured so as to be immutable
  - Can use Service Control Policies (SCP) to prevent sub-accounts from changing logging settings
- Publishing Account Structure
  - Common repository for AMIs, Containers, Code
  - Permits sub-accounts to use pre-approved standardized services or assets
- Information Security Account Structure
  - Hybrid of consolidated security and logging
  - Allows one point of control and audit
  - Logs cannot be tampered with by sub-account users
- Central IT Account Structure
  - IT can manage IAM users and groups while assigning to sub-account roles
  - IT can provide shared services and standardized assets (AMI's, databases, EBS, etc.) that adhere to corporate policy.
- AWS Organizations
  - Organization Units used to apply service control policies and support sharing resources to multiple accounts.
  - Consolidated Billing
  - Consolidated Security
  - Service Control Policies
