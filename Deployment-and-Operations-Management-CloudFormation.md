## Overview

- Infrastructure as Code
- JSON or YAML
- Repeatable, automatic deployments and rollbacks
- Nest common components for reusability
- Supports over 300 Resource Types (components of AWS)
- Supports custom resources via SNS or Lambda

## Concepts

- Templates
  - JSON/YAML text file that contains the instructions for building-out the AWS environment
- Stacks
  - The entire environment described by the template and created, updated, and deleted as a single unit.
- Change Sets
  - A summary of proposed changes to your stack that will allow you to see how those changes might impact your existing resources before implementing them

## Stack Policies

- Protect specific resources within your stack from being unintentionally deleted or updated.
- Add a stack policy via the console or CLI when creating a stack
- Adding a Stack Policy to an existing stack can only be done via CLI
- Once applied, a Stack Policy cannot be removed, but it can be modified via CLI

## Best Practices

- AWS Provides Python "helper scripts" which can help you install software and start services on your EC2 instances
- Use CloudFormation to make changes to your landscape rather than going directly into the resources
- Make use of Change Sets to identify potential trouble spots in your updates
- Use Stack Policies to explicitly protect sensitive portions of your stack
- Use a version control system such as CodeCommit or GitHub to track changes to templates
