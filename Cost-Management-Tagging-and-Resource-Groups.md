## Tagging

- The number one best thing you can do to help manage your AWS assets
- Tags are just arbitrary name/value pairs that you can assign to virtually all AWS assets to serve as metadata
- Tagging strategies can be used for Cost Allocation, Security, Automation, and many other uses...
  - We can use a tag in an IAM policy to implement access controls to certain resources
- Enforcing standardized tagging can be done via AWS Config Rules or custom scripts
  - For example, EC2 instances not properly tagged are stopped or terminated nightly
- Most resources can have up to 50 tags

## Resource Groups

- Resource Groups are groupings of AWS assets defined by tags
- Create custom consoles to consolidate metrics, alarms, and config details around a given tag
- Common resource groupings:
  - Environments: DEV, QA, PRD
  - Project Resources
  - Collection of resources supporting key business processes
  - Resources allocated to various departments or cost centers
