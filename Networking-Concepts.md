## Overview

- Physical layout of AZs and Regions
- VPC concept and how to create one
- Create private and public subnets
- What a NAT is and what "Disable Source/Destination Checks" means
- Route table and routing terminology (default routes, local routes)
- IPv4 Addressing and Subnet Mask Notation (/16, /24, etc)

## OSI Model

- 7 - Application - Away
- 6 - Presentation - Pizza
- 5 - Session - Sausage
- 4 - Transport - Throw
- 3 - Network - Not
- 2 - Data Link - Do
- 1 - Physical - Please

## Layer 2 vs. Layer 3

- Customer Responsibility
  - Layers 3-7
- AWS Responsibility
  - Layers 1-2

## Unicast vs. Multicast

- Unicast - direct conversation between two resources
- Multicast - broadcast to everyone on the network
  - Layer 2
  - Not supported on AWS

## TCP vs. UDP vs. ICMP

- TCP (Layer 4)
  - Connection Based, stateful, ack receipt
  - Web, Email, File Transfer
- UDP (Layer 4)
  - Connectionless, stateless, simple, no retransmission delays
  - Send, send, send
  - Streaming Media, DNS
- ICMP (Layer 3)
  - Used by network devices to exchange info
  - traceroute, ping

## Ephemeral Ports

- Short-lived transport protocol ports used in IP communications
- Above well-known IP ports (above 1024+)
- Dynamic Ports
- Suggested range is 49152 to 65535
  - Linux Kernels use 32568 to 6100
  - Windows default from 1025
- NACL and Security Group implications
- Client determines ephemeral port

## Reserved IP Addresses

- AWS uses certain IP addresses in each VPC as reserved
- 5 IPs are reserved in every VPC subnet - the first 4 and the last
- Example: 10.0.0.0/24
  - 10.0.0.0: Network Address
  - 10.0.0.1: Reserved by AWS for VPC router
  - 10.0.0.2: Reserved by AWS for Amazon DNS
  - 10.0.0.3: Reserved by AWS for future use
  - 10.0.0.255: VPCs don't support broadcast, so this is reserved

## AWS Availability Zones

- Physical to Logical assignment of AZ's is done at the account level
- Done for load balancing across data centers
