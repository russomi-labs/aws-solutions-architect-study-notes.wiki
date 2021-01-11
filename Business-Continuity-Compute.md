## Overview

- Up-to-Date AMIs are critical for rapid fail-over
- AMIs can be copied to other regions for safety or DR staging
- Horizontally scalable architectures are preferred because risk can be spread across multiple smaller machines versus one large machine
- Reserved Instances is the only way to guarantee that resources will be available when needed
- Auto Scaling and Elastic Load Balancing work together to provide automated recover by maintaining minimum instances
- Route 53 Health Checks also provide "self-healing" redirection on traffic
