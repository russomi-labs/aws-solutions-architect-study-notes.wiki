## Overview

- Orchestration service to make it push-button easy to deploy scalable web landscapes
- Wide range of supported platforms -- from Docker to PHP to Java to Node.js
- Multiple Environments within Application (DEV, QA, PRD, etc)
- Great for ease of deployment, but not great if you need lots of control and flexibility

## Constructs

- Application (My Web App)
- Environment (dev, test, prod)
- Application Versions (code)

## Deployment Options

- All at Once
  - All old version instances are terminated and new version instances are spun up
  - Low Deployment Time
  - Downtime? Yes
  - Rollback? Manual
- Rolling
  - One by one, terminates old version and replaces with new instances
  - Low Deployment Time
  - Downtime? No
  - Rollback? Manual
- Rolling with Additional Batch
  - Launch new version instances prior to taking any old version instances out of service
  - Medium Deployment Time
  - Downtime? No
  - Rollback? Manual
- Immutable
  - Launch a full set of new version instances in separate auto-scaling group and only cuts over when health check passes
  - High Deployment Time
  - Downtime? No
  - Rollback? Terminate new instances
- Blue/Green
  - CNAME DNS entry changed when new version is fully up leaving old version in place until new is fully verified
  - High Deployment Time
  - Downtime? No
  - Rollback? Swap URL
