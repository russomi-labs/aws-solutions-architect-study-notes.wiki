## Overview

- Enables a Public/Subscribe design pattern
- Topics = A channel for publishing a notification
- Subscription = Configuring and endpoint to receive messages published on the topic
- Endpoint protocols include HTTP(S), Email, SMS, SQS, Amazon Device Messaging (push notification) and Lambda
- Fan Out Architecture - Event -> SNS -> Topic -> (SES, SQS, Lambda)
