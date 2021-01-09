## Auto-Scaling

- Dynamic Scaling Policy
- EC2 Auto Scaling
- Application Auto Scaling
  - DynamoDB
  - SageMaker Endpoints
  - EC2 Spot Fleet
  - ECS

## Types of Auto-Scaling

- Amazon EC2 Auto Scaling
  - Focused on EC2
  - Setup scaling groups for EC2 instances, health checks to remove unhealthy instances
- Application Auto Scaling
  - API used to control scaling for resources other than EC2 like DynamoDB, ECS, EMR
  - Provides a common way to interact with the scalability of other services
- AWS Auto Scaling
  - Provides centralized way to manage scalability for whole stacks, predictive scaling feature
  - Console that can manage both of the above from a unified standpoint

## EC2 Auto-Scaling Groups

- Automatically provides horizontal scaling (scale-out) for your landscape
- Triggered by an event or scaling action to either launch or terminate instances
- Availability, Cost and System Metrics can all factor into scaling
- Four scaling options:
  - Maintain - Keep a specific or minimum number of instances running
  - Manual - Use maximum, minimum, or specific number of instances
  - Schedule - Increase or decrease instances based on schedule
  - Dynamic - Scale based on real-time metrics of the system

## Launch Configurations

- Specify VPC and subnets for scaled instances
- Attach to a ELB
- Define a Health Check Grace Period
- Define size of group to stay at initial size
- Use scaling policy which can be based on metrics

## Scaling Types

- Maintain
  - Hands-off way to maintain X number of instances
- Manual
  - Manually change desired capacity via console or CLI
- Scheduled
  - Adjust min/max instances based on specific times
- Dynamic
  - Scale in response to behavior of elements in the environment

## EC2 Auto Scaling Policies

- Target Tracking Policy
  - Scale based on a predefined or custom metric in relation to a target value
  - When CPU gets to 70%, scale up
- Simple Scaling Policy
  - Waits until health check and cool down period expires before evaluating new need
- Step Scaling Policy
  - Responds to scaling needs with more sophistication and logic

## Scaling Cooldown Concept for EC2

- Configurable duration that gives your scaling a chance to "come up to speed" and absorb load
- Default cooldown period is 300 seconds
- Automatically applies to dynamic scaling and optionally to manual scaling but not supported for scheduled scaling
- Override default cooldown via scaling-specific cool down

## AWS Application Auto Scaling

- Target Tracking Policy
  - Initiates scaling events to try to track as closely as possible to a given target metric
- Step Scaling Policy
  - Based on a metric, adjusts capacity given certain defined thresholds
- Scheduled Scaling Policy
  - Initiates scaling events based on a predefined time, day or date

## AWS Auto Scaling

- This new service unifies and builds on our existing, service-specific, scaling features.
- It operates on any desired EC2 Auto Scaling groups, EC2 Spot Fleets, ECS tasks, DynamoDB tables, DynamoDB Global Secondary Indexes, and Aurora Replicas that are part of your application, as described by an AWS CloudFormation stack or in AWS Elastic Beanstalk.
- After you create your scaling plan, AWS Auto Scaling combines dynamic scaling and predictive scaling methods together to support your scaling strategy.

## AWS Predictive Scaling

- Predictive scaling can dynamically scale based on learning your load and calculating expected capacity
- Without dynamic scaling, you can just use the data to adjust your own scaling policies
- You can also opt-out of this if you don't want AWS collecting this data
