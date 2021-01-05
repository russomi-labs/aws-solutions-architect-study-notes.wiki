## Athena

- SQL Engine overlaid on S3 based on Presto
- Query raw data objects as they sit in S3
- Use or convert your data to Parquet format if possible for a big performance jump
- Similar to Redshift Spectrum without the need to join data sources

## Quantum Ledger Database

- Based on Blockchain concepts
- Provides an immutable and transparent journal as a service
- Removes need to setup and maintain entire blockchain framework
- Centralized design
- Append-only - hash from previous record is used in hash of new record

## Managed Blockchain

- Fully managed blockchain framework supporting opensource frameworks of Hyperledger Fabric and Ethereum
- Distributed consensus-based - network, members, applications
- Uses QLDB as underlying data store

## Timestream Database

- Fully managed database service
- built to store and analyzing time-series data
- Alternative to DynamoDB or Redshift
- Includes built-in analytics for interpolation and smoothing

## DocumentDB

- MongoDB compatible
- Fully managed
- Multi-AZ HA, scalable, integrated with KMS, backups to S3

## ElasticSearch

- Not to be confused with ElastiCache
- Search Engine
- ELK Stack
- Supports Firehose, IoT Greengrass, Lambda
