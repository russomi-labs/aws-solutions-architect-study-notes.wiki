## Overview

- Management tool for creating, managing and executing batch-oriented tasks using EC2 instances

1. Create a Compute Environment: Managed or Un-managed, Spot or On-Demand, vCPUs
2. Create a Job Queue with priority and assigned to a Compute Environment
3. Create Job Definition: Script or JSON, environment variables, mount points, IAM role, container image, etc.
4. Schedule the Job

## Comparisons and Use Cases

- Step Functions
  - Out of the box coordination of AWS service components
  - Order Processing Flow
- Simple Workflow Service
  - Need to support external processes or specialized execution logic
  - Loan Application Process with Manual Review Steps
- Simple Queue Service
  - Message Queue: Store and forward patterns
  - Image Resize Process
- AWS Batch
  - Scheduled or recurring tasks that do not require heavy logic
  - Rotate Logs Daily on Firewall Appliance
