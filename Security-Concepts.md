## Concepts

- Shared Responsibility Model
- Principle of Least Privilege
- Give users or services nothing more than those privileges required to perform their intended function
- Only when needed

## Security Facets

| Facet          | Description                                        | AWS Example                                                          |
|----------------|----------------------------------------------------|----------------------------------------------------------------------|
| Identity       | Who are you?                                       | Root Account User, IAM User, Temporary Security Credentials          |
| Authentication | Prove that you are who you say you are             | Multi-factor Auth, Client-side SSL Certificate                       |
| Authorization  | Are you allowed to do this?                        | IAM Policies                                                         |
| Trust          | Do other entities that I trust say they trust you? | Cross-Account Access, SAML-based Federation, Web Identity Federation |

## SAML vs. OAuth vs. OpenID

- SAML 2.0
  - Authentication
  - Authorization
  - XML Based Protocol
  - Contains user, group memberships
  - Assertions in XML for authentication, attributes or authorization
  - Best suited for Single Sign-on for enterprise users
- OAuth 2.0
  - Allow sharing of protected assets without sharing credentials
  - Authorization only
  - Issues token to client
  - Application validates token with Authorization server
  - Delegate access, allowing the client applications to access information on behalf of the user
  - Best suited for authorization between apps
- OpenID Connect
  - Identity layer built on top of OAuth 2.0 adding authentication
  - Users REST/JSON message flows
  - Supports mobile, web, and javascript clients
  - Extensible
  - Best suited for Single-Sign-On for Consumer applications
