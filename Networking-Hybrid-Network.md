## Network to VPC Connectivity

- AWS Managed VPN
- AWS Direct Connect
- AWS Direct Connect + VPN
- AWS VPN CloudHub
- Software VPN
- Transit VPC

## AWS Managed VPN

- AWS managed IPsec VPN connection over your existing internet
- Quick and usually simple way to establish a secure tunneled connection to a VPC
- Redundant link for Direct Connect or other VPC VPN
- Pros: Supports static routes or BGP peering and routing
- Cons: Dependent on your internet connection

## AWS Direct Connect

- Dedicated network connection over private lines straight into AWS backbone
- When: require a "big pipe" into AWS, lots of resources and services being provided on AWS to your corporate users
- Pros: More predictable network performance, potential bandwidth cost reduction, up to 10 Gbps provisioned connections, Supports BGP peering and routing
- Cons: May require additional telecom and hosting provider relationships, new networking circuit
- How: Work with your existing Data Networking Provider, Create Virtual Interfaces (VIF) to connect to VPCs (private VIF) or other AWS services like S3 or Glacier (public VIF)

## AWS Direct Connect Plus VPN

- IPsec VPN connection over private lines
- When: Want added security of encrypted tunnel over Direct Connect
  - Enterprise that requires segmentation of traffic between different business units
- Pros: More secure (in theory)
- Cons: More complexity
- How: Work with existing data networking provider

## AWS VPN CloudHub

- Connect locations in a Hub and Spoke manner using AWS's Virtual Private Gateway
- When: Link remote offices for backup or primary WAN access to AWS resources
- Pros: Reuses existing internet connection, Supports BGP routes to direct traffic (for example use MPLS first then CloudHub VPN as secondary)
- Cons: Dependent on Internet connection, no inherent redundancy
- How: Assign multiple Customer Gateways to a VPG, each has their own BGP ASN and unique IP ranges

## Software VPN

- You provide your own VPN endpoint and software
- When: You must manage both ends of the VPN connection for compliance reasons or want to use a VPN option not supported by AWS (OpenVPN)
- Pros: Ultimate flexibility and manageability
- Cons: Design for redundancy across connections
- How: Install VPN software via Marketplace appliance or on an EC2 instance

## Transit VPC

- Common strategy for connecting geographically disperse VPCs and locations in order to create a global network transit center
- Set up one VPC as a passthrough or Hub
- When: Locations and VPC-deployed assets across multiple regions that need to communicate with one another, multi-cloud scenarios
- Pros: Ultimate flexibility and manageability but also AWS-managed VPN hub-and-spoke between VPCs
- Cons: You must design for any redundancy across the whole chain
- How: Providers like Cisco, Juniper Networks, Riverbed have offerings which work with their equipment and AWS VPC

## Resources

- [Troubleshooting AWS Direct Connect - AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Troubleshooting.html)
