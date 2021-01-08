## Concepts

- Intrusion Detection System - watches the network and systems for suspicious activity that might indicate someone trying to compromise a system
- Intrusion Prevention System - Prevent exploits by sitting behind firewalls and scanning and analyzing suspicious content for threads.
- Normally comprised of a Collection/Monitoring system and monitoring agents on each system.
- Logs collected or analyzed in CloudWatch, S4 or third-party tools (Splunk, SumoLogic, etc.) sometimes called a Security Information and Event Management system (SIEM).

## CloudWatch vs. CloudTrail

- CloudWatch
  - Log events across AWS services - Operations
  - Higher-level comprehensive Monitoring and Eventing
  - Log from multiple accounts
  - Logs stored indefinitely
  - Alarms history for 14 days

- CloudTrail
  - Log API activity across AWS services - Think activities
  - More low-level granular
  - Log from multiple accounts
  - Logs stored to S3 or CloudWatch indefinitely
  - No native alarming; Can use CloudWatch alarms
