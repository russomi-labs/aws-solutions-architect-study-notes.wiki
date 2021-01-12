## Overview

- Allows you to run code on-demand without the need for infrastructure
- Supports Node.js, Python, Java, Go, C#
- Extremely useful option for creating serverless architectures
- Code is stateless and executed on an event basis (SNS, SQS, S3, DynamoDB Streams)
- No fundamental limits to scaling a function since AWS dynamically allocates capacity in relation to events.

## Lambda at Scale

- Upload -> SQS -> Lambda -> (Send Email, Resize, Extract Metadata) -> Dead Letter Queue

## AWS Serverless Application Model

- Open source framework for building serverless apps on AWS
- Uses YAML as the configuration language
- Includes AWS CLI-like functionality to create, deploy and update serverless apps using AWS services such as Lambda, DynamoDB and API Gateway.
- Enables local testing and debugging of apps using a Lambda-like emulator via Docker
- Extension of CloudFormation so you can use everything CloudFormation can provide by way of resources and functions.

## Amazon EventBridge

- Designed to link variety of AWS and 3rd party apps to rules logic for launching other event-based actions

## Resources

- [Lambda Limits](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
