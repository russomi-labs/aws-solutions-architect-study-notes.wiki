## Overview

- If possible, choose DynamoDB over RDS because of inherent fault tolerance
- If DynamoDB can't be used, choose Aurora because of redundancy and automatic recovery features
- If Aurora can't be used, choose Multi-AZ RDS.
- Frequent RDS snapshots can protect against data corruption or failure and they won't impact performance of multi-AZ deployment.
- Regional replication is also an option but will not be strongly consistent
- If Database on EC2, HA must be architected

## Redshift

- Currently, Redshift does not support multi-AZ deployments
- Best HA option is to use a multi-node cluster which support data replication and node recovery
- A single node Redshift cluster does not support data replication and you will have to restore from a snapshot on S3 if a drive fails

## ElastiCache

- Memcached
  - Because memcached does not support replication, a node failure will result in data loss
  - Use multiple nodes in each shard to minimize data loss on node failure.
  - Launch multiple nodes across available AZs to minimize data loss on AZ failure
- Redis
  - Use multiple nodes in each shard and distribute the nodes across multiple AZs
  - Enable multi-AZ on the replication group to permit automatic failover if the primary node fails
  - Schedule regular backups of Redis cluster
