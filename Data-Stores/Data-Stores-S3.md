## Amazon S3

### Overview

- Launched in 2006
- Object Store - file path is a key
- Max Object Size is 5TB
- Max Object size in single Put is 5GB
- Use multi-part upload for sizes 100MB+

### Consistency

- Put of New Objects - Read-After-Write
- HEAD/GET before exists - Eventual Consistency
- PUT/DELETE existing file - Eventual Consistency
- Update a single key - Atomic
- Update: S3 now supports read-after-write consistency

### Security

- User-based - IAM Policies
- Resource-based - Object ACL, Bucket Policy
- Order of Evaluation - User -> Bucket Policy -> Object ACL

### Protection

- Multi-factor authentication before delete
- Versioning - new version with each write
- Cross-Region Replication - Security, Compliance, Latency

### Storage Classes

- Use Case Based on Frequently/Infrequently access patterns
- S3 Intelligent Tiering Archive - move data to Glacier or DeepGlacier after time period

### Lifecycle Management

- Optimize Storage Costs
- Apply rules to transition between storage classes
- Destroy after x number years

### Encryption at Rest

- SSE-S3 - uses existing encryption key AES-256
- SSE-C - Upload your own AES-256
- SSE-KMS - Use a key generated and managed by KMS
- Client-Side - Encrypt objects using your own local encryption process before uploading to S3 (PGP, GPG, etc)

### Additional Features

- Transfer Acceleration - CloudFront in reverse
- Requestor Pays vs. Bucket Owner
- Tags - costing, billing, security
- Events - Trigger notifications to SNS, SQS or Lambda
- Static Web Hosting
- BitTorrent - Use the BitTorrent protocol for public content
