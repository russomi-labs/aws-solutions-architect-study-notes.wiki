## Overview

- Managed, Multi-AZ NoSQL data store with Cross-Region Replication option
- Defaults to eventually consistency reads but can request strongly consistency
- Priced on throughput rather than compute
- Provision read and write capacity in anticipation of need
- Autoscale capacity adjusts per configured min/max levels
- On-Demand Capacity for flexible capacity - small premium cost
- Achieve ACID compliance with DynamoDB Transactions

## Relational vs. NoSQL

- Relational - Tables and Fields
- NoSQL - Name Value Pairs - Self-Contained
- Attributes - Name Value Pairs
- Primary Key - Partition Key
- Partition Key and Sort Key

## Secondary Indexes

- Global Secondary Index - Partition key and sort key can be different
- Local Secondary Index - Same partition key, different sort key
- Limitation on the number of indexes and attributes per index
- Indexes take up space

### Use Cases

- Global Secondary Index
  - Fast Query outside of the primary key without a table scan
  - e.g. Query Sales Orders by Customer number

- Local Secondary Index
  - When you already know the partition key and want to quickly query on some other attribute
  - e.g.  I have the sales order number but want only those with a certain Material Number

### Attribute Projections

- Which attributes are projected on to an index
- Think of secondary index as view
- Limited to 20 across all indexes

### Cost vs. Benefit

- Access just a few attributes the fastest way possible
  - Project to Global Secondary Index
  - Cost: Minimal
  - Benefit: Lowest latency to non-key items

- Frequently access some non-key attributes
  - Project to Global Secondary Index
  - Cost: Moderate, aim to offset cost of table scans
  - Benefit: Lowest latency to non-key items

- Frequently access most non-key attributes
  - Project to Global Secondary Index
  - Cost: Double
  - Benefit: Maximum flexibility

- Rarely query but write or update frequently
  - Project keys only for global secondary index
  - Cost: Minimal
  - Benefit: Very fast write or updates for non-partition key items

### Design Best Practices

- Aggregation via projecting attributes to a Global Secondary Index
- Replicas via Global Secondary Indexes using same Partition Key and Sort Key
- Higher WRU limits on table, Higher RCU on replica
