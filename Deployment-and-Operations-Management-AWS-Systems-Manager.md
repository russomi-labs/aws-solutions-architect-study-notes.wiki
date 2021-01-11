## Overview

- Centralized console and tool set for a wide variety of system management tasks
- Designed for managing a large fleet of systems - tens or hundreds
- SSM Agent enables System Manager features and support all OSes back to Windows Server 2003 and Raspbian (Raspberry Pi deployment of Debian)
- SSM Agent installed by default on recent AWS-provided based AMIs for Linus and Windows
- Manages AWS-based and on-premises based systems via the agent

## Services

- Inventory
  - Collect OS, application and instances metadata about instances
  - Which instances have Apache HTTP Server 2.2.x or earlier?
- State Manager
  - Create states that represent a certain configuration is applied to instances
  - Keep track of which instances have been updated to the current stable version of Apache HTTP Server
- Logging
  - CloudWatch Log agent and stream logs directly to CloudWatch from instances
  - Stream logs of our web servers directly to CloudWatch for monitoring and notification
- Parameter Store
  - Shared secure storage for config data, connection strings, passwords, etc.
  - Store and retrieve RDS credentials to append to a config file upon boot
- Insight Dashboards
  - Account-level view of CloudTrail, Config, Trust Advisor
  - Single viewport for any exceptions on config compliance
- Resource Groups
  - Group resource through tagging for organization
  - Create a dashboard for all assets belonging to our Production ERP landscape
- Maintenance Windows
  - Define schedules for instances to patch, update apps, run scripts, and more
  - Define hours of 00:00 to 02:00 as maintenance windows for Patch Manager
- Automation
  - Automating routine maintenance tasks and scripts
  - Stop DEV and QA instances every Friday and restart Monday morning
- Run Command
  - Run commands and scripts without logging in via SSH or RDP
  - Run a shell script on 53 different instances at the same time
- Patch Management
  - Automate process of patching instances for updates
  - Keep a fleet at the same patch level by applying new security patches during next Maintenance Window

## AWS System Manager Documents

- Command Document
  - Run Command
  - State Manager
  - Run Command uses command documents to execute commands.  State Manager uses command documents to apply a configuration.  These actions can be run on one or more targets at any point during the lifecycle of an instance.
- Policy Document
  - State Manager
  - Policy Documents enforce a policy on your targets.  If the policy document is removed, the policy action no longer happens.
- Automation Document
  - Automation
  - Use automation documents when performing common maintenance and deployment tasks such as creating or updating an AMI.
