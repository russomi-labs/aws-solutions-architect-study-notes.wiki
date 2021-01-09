## DynamoDB Scaling

- Throughput
  - Read Capacity Units
  - Write Capacity Units
- Size
  - Max item size is 400KB

## DynamoDB Terminology

- Partition
  - A physical space where DynamoDB data is stored
- Partition Key
  - A unique identifier for each record
  - Also called Hash Key
- Sort Key
  - In combination with a partition key, optional second part of a composite key that defines storage order
  - Sometimes called a range key

## Read/Write Capacity

- The read/write capacity mode controls how you are charged for read and write throughput and how you manage capacity.

## Partitions and Data Distribution

- Amazon DynamoDB stores data in partitions. A partition is an allocation of storage for a table, backed by solid state drives (SSDs) and automatically replicated across multiple Availability Zones within an AWS Region.
- Global secondary indexes in DynamoDB are also composed of partitions. The data in a global secondary index is stored separately from the data in its base table, but index partitions behave in much the same way as table partitions.

## DynamoDB - Partition Calculations

- By Capacity - (Total RCU / 3000) + (Total WCU / 1000)
- By Size - Total Size / 10 GB
- Total Partitions - Round up MAX(by capacity, by size)

## DynamoDB - Partition Calculation Example

- 10GB Table
- 2000 RCU and WCU

- By Capacity - (2000 RCU / 3000) + (2000 WCU / 1000) = 2.66
- By Size - 10 GB / 10 GB = 1
- Total Partitions - Round up MAX(by capacity, by size) = 3 partitions

## On-Demand Scaling for DynamoDB

- Alternative to Auto-Scaling
- Useful if you can't deal with scaling lag or truly have no idea of the anticipated capacity requirements
- Instantly allocated capacity as needed with no concept of provisioned capacity
- Costs more than traditional provisioning and auto-scaling

## DynamoDB Accelerator (DAX)

- Good Uses
  - Require fastest possible reads such as live auctions or security trading
  - Read-intensive scenarios where you want to offload the reads from DynamoDB
  - Repeated reads against a large set of DynamoDB data
- Bad Uses
  - Write-intensive applications that don't have many reads
  - Applications where you use client caching methods
