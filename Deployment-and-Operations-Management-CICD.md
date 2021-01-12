## Overview

- Continuos Integration
  - Merge code changes back to main branch as frequently as possible with automated testing as you go.
- Continuos Delivery
  - You have automated your release process to the point you can deploy at the click of a button.
- Continuos Deployment
  - Each code change that passes all stages of the release process is released to production with no human intervention required

## Considerations

- Objective is to create smaller, incremental improvements and features
- Lowers deployment risk and tries to limit negative impact
- Test Automation must be strong
- Feature toggle patterns useful for dealing with in-progress features not ready for release (vs branching)
- Microservices architecture lend themselves well to CI/CD practices

## Resources

- [How to Use Cross-Account ECR Images in AWS CodeBuild for Your Build Environment](https://aws.amazon.com/blogs/devops/how-to-use-cross-account-ecr-images-in-aws-codebuild-for-your-build-environment/)
- [Practicing Continuous Integration and Continuous Delivery on AWS](https://d1.awsstatic.com/whitepapers/DevOps/practicing-continuous-integration-continuous-delivery-on-AWS.pdf)
