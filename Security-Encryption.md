## Concepts

- Encryption at Rest
  - Data is encrypted where it is stored such as on EBS, on S3, in an RDS database, or in an SQS queue waiting to be processed

- Encryption in Transit
  - Data is encrypted as it flows through a network or process, such as SSL/TLS for HTTPS, or with IPSec for VPN connections.

## Key Management Service (KMS)

- Key storage, management and auditing
- Tightly integrated into Many AWS services like Lambda, S3, EBS, EFS, DynamoDB, SQS, etc.
- You can import your own keys or have KMS generate them
- Control who manages and accesses keys via IAM users and roles
- Audit use of keys via CloudTrail
- Differs from Secret Manager as it is purpose-built for encryption key management
- Validated by many compliance schemes (PCI DSS Level 1, FIPS 140-2 Level 2)

## CloudHSM

- Dedicated hardware device, Single Tenant
- Must be within a VPC and can access via VPC Peering
- Does not natively integrate with many AWS services like KMS, but requires custom application scripting
- Offload SSL from web servers, act as an issuing CA, enable TDS for Oracle databases

## AWS Certificate Manager

- Managed service that lets you provision, manage, and deploy public or private SSL/TLS certificates
- Directly integrated into many AWS services like CloudFront, ELB, and API Gateway
- Free public certificates to use with AWS services, no need to register via a 3rd party
- Ability to import 3rd party certificates
- Supports wildcard domains (*.domain.com) to cover all your subdomains
- Managed certificate renewal
- Can create a managed Private Certificate Authority as well for internal or proprietary apps, services or devices
