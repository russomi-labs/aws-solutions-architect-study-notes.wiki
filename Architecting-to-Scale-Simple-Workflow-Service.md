## Overview

- Create distributed asynchronous systems as workflows
- Supports both sequential and parallel processing
- Tracks the state of your workflow which you interact and update via API
- Best suited for human-enabled workflows like an order fulfillment or procedural requests
- AWS recommends new applications use Step Functions over SWF

## Activity Worker and Decider

- Activity Worker - A program that interacts with the AWS SWF service to get tasks, process tasks and return results
- Decider - A program that controls coordination of tasks as their ordering, concurrency, and scheduling
