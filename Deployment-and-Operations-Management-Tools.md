## AWS Config

- Allows you to assess, audit and evaluate configurations of your AWS resources
- Very useful for Configuration Management as part of an ITIL program
- Creates a baseline of various configuration settings and files that can track variations against that baseline
- AWS Config Rules can check resources for certain desired conditions and if violations are found the resources are flagged as "noncompliant"
- Examples:
  - Is Backup enabled on RDS?
  - Is CloudTrail enabled on the AWS Account?
  - Are EBS volumes encrypted?

## AWS OpsWorks

- Managed instance of Chef and Puppet - two popular automation platforms
- Provide configuration management to deploy code, automate tasks, configure instances, perform upgrades, etc.
- Has three offerings: OpsWorks for Chef Automation, OpsWorks for Puppet Enterprise, and OpsWorks Stacks.
- OpsWorks for Chef Automate and Puppet Enterprise are fully managed implementation of each respective platform.
- OpsWorks Stacks is an AWS creation and uses an embedded Chef solo client installed on EC2 instances to run Chef recipes.
- OpsWorks Stacks support EC2 instances and on-prem servers as well with an agent
- OpsWorks Stacks offers three types of scaling:
  - 24/7 for instances that remain on all the time;
  - time-based for instances that can be scheduled for a certain time of day and on certain days of the week;
  - and load-based scaling which will add instances based on metrics.

## AWS OpsWorks Stacks

- Stacks are collections of resources needed to support a service or application
- Layers represent different components of the application delivery hierarchy
- EC2 instances, RDS instances, and ELBs are examples of Layers
- Stacks can be cloned -- but only within the same region
- OpsWorks is a global service, but when you create a stack, you must specify a region and that stack can only control resources in that region.

## Resources

- [Best Practices: Optimizing the Number of Application Servers - AWS OpsWorks](https://docs.aws.amazon.com/opsworks/latest/userguide/best-practices-autoscale.html)
