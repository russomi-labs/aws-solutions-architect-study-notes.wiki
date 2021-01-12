## VPC to VPC Connectivity

- VPC Peering
- AWS PrivateLink
- VPC Endpoints

## VPC Peering

- AWS-provided network connectivity between VPCs
- When: Multiple VPCs need to communicate or access each others resources
- Pros: Uses AWS backbone, does not use the internet
- Cons: Transitive routing not supported
- How: VPC Peering request, accepter accepts request (works across accounts)

## AWS Private Link

- AWS provided network connectivity between VPCs and/or AWS services using interface endpoints.
- When: Keep Private Subnets truly private by using the AWS backbone to reach other services rather than use the public internet
- Pros: Redundant - uses AWS backbone
- Cons: N/A
- How: Create Endpoint for needed AWS or Marketplace service in all needed subnets; access via the provided DNS hostname

## VPC Endpoints

- Interface Endpoint
  - Elastic Network Interface
  - Uses DNS entries to redirect traffic
  - API Gateway, Cloudformation, CloudWatch, etc.
  - Secure via Security Groups

- Gateway Endpoints
  - A gateway that is a target for a specific route
  - Uses prefix lists in the route table to redirect traffic
  - Amazon S3
  - DynamoDB
  - VPC Endpoint Policies

## Internet Gateways

Purpose 1: Provide route table target for Internet-bound traffic
Purpose 2: Perform NAT for instances with Public IP addresses

- Horizontally scaled, redundant and highly available
- Allows communication between VPC and Internet
- No availability risk or bandwidth constraints
- If your subnet is associated with a route to the internet, then it is a public subnet
- Supports IPv4 and IPv6
- Does not perform NAT for instances with private IPs

## Egress-Only Internet Gateway

- IPv6 addresses are globally unique Public by default
- Provide outbound internet access for IPv6 addressed instances
- Prevents inbound access to those IPv6 instances
- Stateful - forwards traffic from instance to internet and sends back response
- Must create a custom route for `::/0` to the Egress-Only Internet Gateway
- Use Egress-Only Internet Gateway instead of NAT for IPv6

## NAT Instance

- EC2 instance from a special AWS-provided AMI
- Translate traffic from many private IP instances to a single public IP and back
- Does not allow public internet initiated connections into private instances
- Not supported for IPv6 (use Egress-Only Gateway)
- NAT instance must live on a public subnet with route to Internet Gateway
- Private instances in private subnet must have route to the NAT instance, usually the default route destination on 0.0.0.0/0.

## NAT Gateway vs. NAT Instance

| Capability      | NAT Gateway                         | NAT Instance                           |
|-----------------|-------------------------------------|----------------------------------------|
| Availability    | HA within AZ                        | Need to setup                          |
| Bandwidth       | Up to 45 Gbps                       | Depends on instance type               |
| Maintenance     | Managed by AWS                      | Need to setup                          |
| Performance     | Optimized for NAT                   | Amazon Linux configured to perform NAT |
| Public IP       | Elastic IP that can not be detached | Elastic IP that can b detached         |
| Security Groups | No                                  | Yes                                    |
| Bastion Server  | Not supported                       | Yes                                    |

## Routing

- VPC Context
  - Route Tables
  - Border Gateway Protocol

- Route 53 Context
  - Routing Policies

- Elastic Load Balancer Context
  - Request Routing

## Routing Tables

- VPCs have an implicit router and main routing table
- You can modify the main routing table or create new tables
- Each route table contains a local route for the CIDR block
- Most specific route for an address wins

| Destination    | Target        |
|----------------|---------------|
| 10.0.0.0/16    | local         |
| 192.168.0.0/24 | vpg-xxxxxxxx  |
| 0.0.0.0/0      | nat-xxxxxxxx  |
| pl-xxxxxxxx    | vpce-xxxxxxxx |

## Border Gateway Protocol

- Popular routing protocol for the internet
- "Propagates" information about the network to allow for dynamic routing
- Required for Direct Connect, Optional for VPN
- Alternative to BGP is static routes
- AWS supports BGP community tagging as a way to control traffic scope and route preference
- Required TCP port 179 + ephemeral ports
- Autonomous System Number (ASN) = Unique endpoint identifier
- Weighting is local to the router and higher weight is preferred path for outbound traffic

## Enhanced Networking

- Generally used for High Performance Computing use-case
- Uses single route I/O virtualization (SR-IOV) to deliver higher performance than traditional virtualized network interfaces
- Driver required -- included in Amazon Linux HVM AMI
- Intel 82599 VF Interface - 10 Gbps
- Elastic Network Adapter - 25 Gbps

## Placement Groups

| Type | Clustered                                                        | Spread                                                           | Partition                                                                |
|------|------------------------------------------------------------------|------------------------------------------------------------------|--------------------------------------------------------------------------|
| What | instances are placed in a low latency group within an AZ         | Instances spread across underlying hardware                      | Instances are grouped into partitions and spread across racks            |
| When | Need low network latency and/or high network throughput          | Reduce risk of simultaneous failure if underlying hardware fails | Reduce risk of correlated hardware failure for multi- instance workloads |
| Pros | Get the most out of Enhanced Networking Instances                | Can span multiple AZ's                                           | Better for large distributed or replicated workloads than Spread         |
| Cons | Finite capacity: recommend launching all you might need up front | Max of 7 instances running per group per AZ                      | Not supposed for Dedicated Hosts                                         |

## Route 53

- Register Domain Names
- Check the health of your domain resources
- Route internet traffic for your domain

Things you should know:

- What is a DNS?
- DNS record types (A, CNAME, MX, TXT, etc)
- Route 53 Concepts (alias, hosted zone, etc)
- Why is it called route 53?

## Route 53 Routing Policies

| Policy             | Route 53 Functionality                                |
|--------------------|-------------------------------------------------------|
| Simple             | Here is the destination for that name                 |
| Failover           | Route to backup if primary is down                    |
| Geo-location       | Route to nearest resource based on source location    |
| Geo-proximity      | Closer to us-east-1 than us-west-2, send to us-east-1 |
| Latency            | Direct to the resources with the lowest latency       |
| Multi-value Answer | Returns multiple IPs, like a simple load balancer     |
| Weighted           | Route to resources based on weight assigned to each   |

## CloudFront

- Distributed content delivery service
- Simple static asset caching up to 4k live and on-demand video streaming
- Integrated with Amazon Certificate Manager and supports SNI
- SNI supports serving multiple certificates from the same IP address
- Client sends host header to indicate which site name is being requested

## SSL, TLS, SNI

- 1995 - SSL v2
- 1996 - SSL v3
- 1999 - TLS v1.0 - Backwards compatible with SSL
- 2005 - TLS v1.1
- 2008 - TLS v1.2
- 2018 - TLS v1.3

## Elastic Load Balancing

- Distributes inbound connections to one or many backend endpoints
- Application Load Balancer (Layer 7)
- Network Load Balancer (Layer 4)
- Classic Load Balancer (deprecated - Layer 4 or Layer 7)
- Public or Private workloads
- Consume IP address within a VPC Subnet

## Elastic Load Balancer Features

- Zonal Failover
- VPC Only
- Health Checks
- Cross-Zone Load Balancing - Cross-zone load balancing ensures that requests are equally spread across all available instances, regardless of AZ.
- Cloudwatch Metrics
- SSL Offloading
- Resource-based IAM Permissions

## Application Load Balancer Features

- HTTPS, HTTP
- Path or Host-based routing
- WebSockets
- SNI
- Sticky Sessions
- Static IP, Elastic IP - Only through AWS Global Accelerator
- User Authentication

## Network Load Balancer Features

- TCP, UDP, TLS
- WebSockets
- SNI
- Sticky Sessions
- Static IP, Elastic IP

## Elastic Load Balancer Features - Routing

- Network Load Balancers
  - Port Number
  - TCP connections to backend are persisted for the duration of the connection

- Application Load Balancers
  - Host-based routing
  - Path-based routing
  - HTTP header-based routing
  - HTTP method-based routing
  - Query string parameter-based routing
  - Source IP address CIDR-based routing

## Resources

- [How Elastic Load Balancing Works - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
