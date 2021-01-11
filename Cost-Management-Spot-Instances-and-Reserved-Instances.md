## Reserved Instances

- Purchase or agree to purchase usage of EC2 instances in advance for a significant discount over On-Demand pricing
- Provide capacity reservation when used in a specific AZ
- AWS Billing automatically applies discounted rates when you launch an instance that matches your purchased RI
- EC2 has three RI types: Standard, Convertible, and Scheduled
- Can be shared across multiple accounts within Consolidated Billing
- If you find you don't need your RIs you can try to sell them on the Reserved Instance Marketplace

### Standard

- Terms: 1 or 3 year
- Discount: 40% - 80%
- Change AZ, Instance Size, Networking Type: Yes via API or console
- CHange Instance family, OS, Tenancy, Payment Options: No
- Benefit from Price Reductions: No
- Sellable on Reserved Instance Marketplace: Yes (US only)

### Convertible

- Terms: 1 or 3 year
- Discount: 31% - 54%
- Change AZ, Instance Size, Networking Type: Yes via API or console
- CHange Instance family, OS, Tenancy, Payment Options: Yes
- Benefit from Price Reductions: Yes
- Sellable on Reserved Instance Marketplace: Coming Soon

## RI Attributes

- Instance Type - CPU, Memory, Networking
- Platform - Linux, SUSE Linux, RHEL, Microsoft Windows, Microsoft SQL Server
- Tenancy - Default (shared) or Dedicated
- Availability Zone (optional)
  - If AZ is selected, RI is reserved and discount applies to that AZ (Zonal RI)
  - If AZ is not selected, no reservation is created but the discount is applied to any instance in the family in any AZ in the region (Regional RI)
- You can change a Zonal RI to Regional RI via the console or API

## Zonal RI

- Only Zonal RI are reserved

## Regional RI

- No AZ specified, can be used in any AZ

## RI Size Flexibility

- Only available in Regional RI
- Only available for Linux/Unix Regional RIs with default tenancy.  Not available for Windows, RHEL or SUSE.

## Spot Instances

- Excess EC2 capacity that AWS tries to sell on a market exchange basis
- Customer creates a Spot Request and specifies AMI, desired instance types and other key information
- Customer defines highest price willing to pay for an instance.  If capacity is constrained and others are willing to pay more, your instance might get terminated or stopped.
- Spot request can be a "fill and kill", "maintain", or "duration-based"
- For "One-Time Request", instance is terminated and ephemeral data lost.
- For "Request and Maintain" instance can be configured to Terminate, Stop or Hibernate until price point can be met again.

## Dedicated Instances

- Virtualized instances on hardware just for a single customer via AWS Account
- May share hardware with other non-dedicated instances in the same account
- Available as On-Demand, Reserved Instances, and Spot Instances
- Cost additional $2 per hour per region

## Dedicated Hosts

- Physical servers dedicated to specific customer use
- You then have control over which instances are deployed on that host
- Available as On-Demand or with Dedicated Host Reservation
- Useful if you have server-bound software licenses that use metrics like per-core, per-socket or per-VM
- Each dedicated host can only run one EC2 instance size and type.

> Amazon EC2 Dedicated Hosts allow you to use your eligible software licenses from vendors such as Microsoft and Oracle on Amazon EC2, so that you get the flexibility and cost effectiveness of using your own licenses, but with the resiliency, simplicity and elasticity of AWS. An Amazon EC2 Dedicated Host is a physical server fully dedicated for your use, so you can help address corporate compliance requirements.
