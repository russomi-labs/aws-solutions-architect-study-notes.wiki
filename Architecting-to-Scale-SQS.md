## Overview

- Reliable, highly-scalable, hosted message queuing service
- Available integration with KMS for encrypted messaging
- Transient storage - default 4 days, max 14 days
- Optionally supports First-In, First-Out queue ordering
- Maximum message size of 256KB but using a special Java SQS SDK you can have messages as large as 2GB.

## Loosely Coupled Architecture

- Supports smoothing our spike-y traffic
- Standard Queue - Does not support ordering messages
- FIFO Queue - First in, First out ordering

## Amazon MQ

- Managed implementation of Apache ActiveMQ
- Fully managed and highly available within a region
- ActiveMQ API and support for JMS, NMS, MQTT, and WebSocket
- Designed as a drop-in replacement for on-premise message brokers
- Use SQS if you are creating a new application from scratch
- Use MQ if you want an easy low-hassle path to migrate from existing message brokers to AWS
