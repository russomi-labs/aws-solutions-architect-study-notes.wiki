## Overview

- Backup and Restore - Long failover and recovery time, low cost
- Pilot Light
- Warm Standby
- Multi-Site - Short failover and recovery time, high cost

## Backup and Restore

- Pro
  - Common entry point into AWS
  - Minimal effort to configure
- Con
  - Least flexibility
  - Analogous to off-site backup storage

## Pilot Light

- Pro
  - Cost effective way to maintain a "hot site" concept
  - Suitable for a variety of landscapes and applications
- Con
  - Usually requires manual intervention for failover
  - Spinning up cloud environments will take minutes or hours
  - Must keep AMIs up-to-date with on-prem counterparts

## Warm Standby

- Pro
  - All services are up and ready to accept a failover faster within minutes or seconds
  - Can be used as a shadow environment for testing or production staging
- Con
  - Resources would need to be scaled to accept production load
  - Still requires some environment adjustments by could be scripted

## Multi-Site

- Pro
  - Ready all the time to take full production load -- effectively a mirrored data center
  - Fails over in seconds or less
  - No or little intervention required to fail over
- Con
  - Most expensive DR option
  - Can be perceived as wasteful as you have resources just standing around waiting for the primary to fail
