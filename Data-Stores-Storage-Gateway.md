## Storage Gateway

### Overview

- Virtual Machine
- Supports on-prem (VMWare or HyperV)
- Dell hardware appliance
- Local storage resources backed by AWS S3 and Glacier
- Often used in disaster recovery
- Useful to cloud migrations
- Synchronize data over time

### Modes

- File Gateway - store files in S3 via NFS or SMB mount point
  - NFS, SMB
- Volume Gateway Shared Mode - Async replication of on-prem data to S3
  - iSCSI
- Volume Gateway Cached Mode - Primary data stored in S3 with frequently accessed data cached locally
  - iSCSI
- Tape Gateway - Virtual Media changer and tape library with existing backup software
  - iSCSI
