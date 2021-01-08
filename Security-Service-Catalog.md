## Concepts

- Framework allowing admins to create pre-defined products and landscapes for their users
- Granular control over which users have access to which offerings
- Makes use of adopted IAM roles so users don't need underlying service access
- Allows end users to be self-sufficient while upholding enterprise standards for deployments
- Based on CloudFormation templates
- Administrators can version and remove products.  Existing running product versions will not be shutdown.

## AWS Service Catalog Constraints

- Launch Constraint
  - IAM role that Service Catalog assumes when an end-user launches a product.
  - Without a launch constraint, the end-user must have all permissions needed within their own IAM credentials.
- Notification Constraint
  - Specifies the SNS topic to receive notifications about stack events.
  - Can get notifications when products are launched or have problems.
- Template Constraint
  - One or more rules that narrow allowable values an end-user can select.
  - Adjust product attributes based on choice a user makes.
  - Example: Only allow certain instance types for DEV environment.

## Multi-Account Scenarios

- Shared Portfolio
- Imported Portfolio
- Local Portfolio
