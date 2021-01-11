## Overview

- Big Bang - Low Time / High Risk
- Phased Rollout - High Time / Low Risk
- Parallel Adoption - High Time / Low Risk

## Types of Deployments

- Rolling Deployment
- A/B Testing
- Canary Release
- Blue-Green Deployment

## Blue-Green Deployments

"The goal of blue/green deployments is to achieve immutable infrastructure, where you don't make changes to your application after it's deployed, but redeploy
altogether."

## Blue-Green Methods

- Update DNS with Route 53 to point to a new ELB or instance
- Swap Auto-scaling Group already primed with new version instances behind the ELB
- Change Auto-Scaling Group Launch Configuration to use new AMI version and terminate old instances.
- Swap environment URL of Elastic Beanstalk
- Clone stack in AWS OpsWorks and update DNS

## Blue-Green Contraindication

- Data store schema is too tightly coupled to the code changes
- The upgrade requires special upgrade routines to be run during deployment
- Off-the-shelf products might not be blue-green friendly
