## Overview

- Can deliver content to your users faster by caching static and dynamic content at edge locations.
- Dynamic content delivery is achieved using HTTP cookies forwarded from your origin.
- Supports Adobe Flash Media Server's RTMP protocol but you have to choose RTMP delivery method.
- Web distributions also support media streaming and live streaming byt use HTTP or HTTPS.
- Origins can be S3, EC2, ELB, or another web server.
- Multiple origins can be configured.
- Use behaviors to configure serving up origin content based on URL paths.

## Invalidation Requests

- Simply delete the file from the origin and wait for the TTL to expire.
- Use the AWS Console to request invalidation for all content or a specific path such as `/images/*`
- Use the CloudFront API to submit an invalidation request
- Use third-party tools to perform CloudFront invalidation (CloudBerry, Ylastic, CDN Planet CloudFront Purge Tool)

## Other features

- Zone Apex Support e.g. domain.com
- Geo-Restrictions - Allow and Deny lists by Country
