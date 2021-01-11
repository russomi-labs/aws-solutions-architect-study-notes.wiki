## Overview

- Amazon ECS
  - AWS-specific platform that supports Docker containers
  - Considered simpler to learn and use
  - Leverages AWS services like Route 53, ALB and CloudWatch
  - "Tasks" are instances of containers that are run on underlying compute but more or less isolated
  - Limited extensibility

- Amazon EKS
  - Compatible with upstream k8s so its easy to lift and shift from other k8s.
  - Considered more feature-rich and complex with a steep learning curve
  - A hosted k8s platform that handles many things internally
  - "Pods" are containers collocated with one another and can have shared access to each other
  - Extensible via a wide variety of third-party and community add-ons

## Launch Types

- Amazon EC2
  - You explicitly provision EC2 instances
  - You're responsible for upgrading, patching, care of EC2 pool
  - You must handle cluster optimization
  - More granular control over infrastructure
- Amazon Fargate Launch Type
  - The control plan asked for resources and Fargate automatically provisions
  - Fargate provisions compute as needed
  - Fargate handles cluster optimization
  - Limited control as infrastructure is automated
