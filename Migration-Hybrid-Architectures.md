## Concepts

- Hybrid Architectures make use of cloud resources along with on-premises resources
- Very common first step as a pilot for cloud migrations
- Infrastructure can augment or simply be extensions of on-prem platforms - e.g. VMware
- Ideally integrations are loosely coupled - each can exist without extensive knowledge of the other side.

## Storage Gateway

- Storage Gateway creates a bridge between on-prem and AWS
- Seamless to end-users
- Common first step into the cloud due to low risk and appealing economics

## Middleware

- Often a great way to leverage cloud services
- Loosely-coupled, canonical-based

## VMware

- VMware vCenter Plug-in allows transparent migration of VMs to and from AWS
- VMware Cloud furthers concept with more public cloud-native features

## Migration Tools

- Storage Migration
- Server Migration Service
- Database Migration Service
- Application Discovery Service
- AWS Migration Hub

## Storage Migration

- AWS Storage Gateway
- AWS Snowball

## Server Migration Service

- Automates migration of on-premises VMware vSphere or Microsoft Hyper-V/SCVMM virtual machines to AWS.
- Replicates VMs to AWS, syncing volumes and creating periodic AMIs
- Minimizes cutover downtime by syncing VMs incrementally
- Supports Windows and Linux VMs only
- Server Migration Connector is downloaded as a virtual appliance into your vSphere or Hyper-V setup

## Database Migration Service

- Data Migration Service (DMS) along with the Schema Conversion Tool (SCT) helps customers migrate database to AWS RDS or EC2-based databases.
- SchemaConversionToolcancopydatabaseschemasfor homogenous migrations (same database) and convert schemas for heterogeneous migrations (different database.)
- DMS is used for smaller, simpler conversions and also supports MongoDB and DynamoDB.
- SCT used for larger, more complex datasets like data warehouses
- DMS has replication function for on-prem to AWS or to Snowball or S3

## Application Discovery Service

- Gathers information about on-premises data centers to help in cloud migration planning.
- Helps to identify full inventory or status of all their data center assets
- Collects config, usage and behavior data from your servers to help in estimating TCO of running on AWS
- Can run as agent-less (VMware environment) or agent-based (non-VMware environment)
- Only supports those OSes that AWS supports (Linux and Windows)

## AWS Migration Hub

- Provides a single location to track the progress of application migrations across multiple AWS and partner solutions.
- Using Migration Hub allows you to choose the AWS and partner migration tools that best fit your needs, while providing visibility into the status of migrations across your portfolio of applications.
- Migration Hub also provides key metrics and progress for individual applications, regardless of which tools are being used to migrate them.
- This allows you to quickly get progress updates across all of your migrations, easily identify and troubleshoot any issues, and reduce the overall time and effort spent on your migration projects.

## CIDR Reservations

- Ensure your IP addresses will not overlap between VPC and on-prem
- VPCs support IPv4 netmasks range from /16 to /28
  - /16 = 255.255.0.0 = 65,536 addresses
  - /28 = 255.255.255.240 = 16 addresses
- Remember: 5 IPs are reserved in every VPC subnet that will take up addresses
- /28 = 255.255.255.240 = 16 addresses = 14 usable minus 3 reserved addresses in a VPC = 11 available in VPC

## Network Migrations

- Most organizations start with a VPN connection to AWS
- Migrate to Direct Connect and keep VPN as backup
- Transition from VPN to Direct Connect can be seamless via BGP
- Configure VPN and Direct Connect within the same BGP prefix
- From AWS, Direct Connect path is always preferred
- Ensure Direct Connect path is the preferred route from on-prem to AWS via BGP weighting or static routes

## Snow Family

- Evolution of AWS Import/Export process
- Move massive amounts of data to and from AWS
- Data transfer as fast or as slow as you are willing to pay a common carrier (UPS, FedEx, etc)
- Encrypted at rest / transit

## Snow Types

- AWS Import/Export - Ship an external hard drive to AWS and AWS copies to S3
- AWS Snowball - NAS in a box AWS ships to you.  You copy over up to 80TB of data and ship it back to AWS to copy to S3
- AWS Snowball Edge - Same as Snowball, but with onboard Lambda and clustering
- AWS Snowmobile - Shipping container and truck for transfers up to 100PB

