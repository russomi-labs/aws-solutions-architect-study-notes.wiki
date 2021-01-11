## EBS Volumes

- Annual Failure Rate less than 0.2% compared to commodity hard drive at 4%
  - Given 1000 EBS Volumes, expect around 2 to fail per year
- Availability target of 99.999%
- Replicated automatically within a single AZ
- Vulnerable to AZ failure. Plan accordingly.
- Easy to snapshot, which is stored on S3 and multi-AZ durable.
- You can copy snapshots to other regions as well.
- Supports RAID configurations.

## RAID configurations

- RAID0
  - High Read
  - High Write
  - No Redundancy
  - Total Volume IOPS and Throughput improvement
- RAID1
  - Medium Read
  - Medium Write
  - 1 drive can fail
  - 50% capacity
  - Improved redundancy without IOPS or Throughput improvement

## S3 Storage

- Standard Storage Class (99.99% availability = 52.6 minutes / year)
- Standard Infrequent Access (99.9% availability = 8.76 hours / year)
- One-zone Infrequent Access (99.5% availability = 1.83 days / year)
- Eleven 9s of durability (99.999999999%)
- Standard & Standard-IA have multi-AZ durability; One-zone only has single AZ durability.
- Backing service for EBS snapshots and many other AWS services

## Amazon EFS

- Implementation of the NFS file system
- True file system as opposed to block storage (EBS) or object storage (S3)
- File locking, strong consistency, concurrently accessible
- Each file object and metadata is stored across multiple AZs
- Can be accessed from all AZs concurrently
- Mount targets are highly available

## Amazon Storage Gateway

- Good way to migrate on-prem data to AWS for offsite backup
- Best for continuos sync needs

## Snowball

- Various options for migrating data to AWS based on volume
- Only for batch transfers of data

## Glacier

- Safe offsite archive storage
- Long-term storage with rare retrieval needs
