## Credential and Access Management

- Know what IAM is and components
- Users, Groups, Roles, Policies
- Resource-based Policies vs. Identity-Based Policies
- Know how to read and write policies in JSON
- Services -> Actions -> Resources

## Token Vending Machine Concept

- Common way to issue temporary credentials for mobile app development
- Anonymous TVM - Used as a way to provide access to AWS services only, does not store user identity
- Identity TVM - used for registration and login, and authorizations
- AWS now recommends that mobile developers use Cognito and the related SDK

## AWS Secrets Manager

- Store passwords, encryption keys, API keys, SSH keys, PGP keys
- Alternative to storing passwords or keys in a "vault"
- Can access secrets via API with fine-grained access control provided by IAM
- Automatically rotate RDS database credentials for MySQL, PostgreSQL, and Aurora
- Better than hard-coding credentials in scripts or applications
