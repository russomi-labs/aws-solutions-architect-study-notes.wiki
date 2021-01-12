## Overview

- Appropriate Provisioning
- Right-Sizing
- Purchase Options
- Geographic Selection
- Managed Services
- Optimized Data Transfer

## Appropriate Provisioning

- Provision the resources you need and nothing more
- Consolidate where possible for greater density and lower complexity (multi-database RDS, containers)
- CloudWatch can help by monitoring utilization

## Right-Sizing

- Using lowest-cost resources that still meet the technical specifications
- Architecting for most consistent use of resources is best versus spikes and valleys
- Loosely coupled architectures using SNS, SQS, Lambda and DynamoDB can smooth demand and create more predictability and consistency

## Buffer Based Approach

- The buffer-based approach to controlling costs is discussed in the Cost Optimization Pillar of the AWS Well-Architected Framework.
- A buffer is a mechanism to ensure that applications can communicate with each other when they are running at different rates over time.
- By decoupling the throughput rate of a process, you can better govern and smooth demand--creating a less volatile and reactionary landscape. As a result, costs can be reduced by optimizing for the steady state.

## Purchase Options

- For permanent applications or needs, Reserved Instances provide the best cost advantage
- Spot instances are best for temporary horizontal scaling
- EC2 Fleet lets you define target mix of On-Demand, Reserved and Spot instances

## Geographic Selection

- AWS Pricing can vary from region to region
- Consider potential savings by locating resources in a remote region if local access is not required.
- Route 53 and CloudFront can be used to reduce potential latency of a remote region

## Managed Services

- Leverage managed services such as MySQL RDS over self-managed options such as MySQL on EC2
- Cost savings gained through lower complexity and manual intervention
- RDS, RedShift, Fargate, and EMR are great examples of fully-managed services that replace traditionally complex and difficult installations with push-button ease.

## Optimized Data Transfer

- Data going out and between AWS regions can become a significant cost component
- Direct Connect can be a more cost-effective option given data volume and speed

## Resources

- [Cost Optimization Pillar - AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
