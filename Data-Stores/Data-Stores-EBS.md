## Elastic Block Storage

### Overview

- Virtual Hard Drives
- EC2 Only
- Tied to a specific AZ
- Options for IOPS, Throughput, and Cost

### EBS vs. Instance Storage

- Instance Storage is temporary
- Data goes away when instance is stopped
- EBS supports snapshots
- Move to other instances
- Direct Attached vs. Network Attached Storage (EBS)

### Snapshots

- Backup strategy
- Share Data with other users/accounts
- Migrate system to a new AZ or Region
- Convert unencrypted volumes to an encrypted volume

### Data Lifecycle Manager

- Schedule snapshots for volumes or instance every x hours
- Retention Rules to remove stale backups
