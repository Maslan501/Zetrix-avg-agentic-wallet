# Table of contents

## Agent Verification Gateway (AVG)

* [Overview](README.md)
* [Getting Started](getting-started/README.md)
  * [Architecture](getting-started/architecture.md)
  * [End-to-End Flow](getting-started/end-to-end-flow.md)
  * [AVG Flows](getting-started/avg-flows.md)
  * [Service Integration Quickstart](getting-started/integration-quickstart.md)
  * [Tier Mapping Guide](getting-started/tier-mapping-guide.md)
* [API Specification](api-specification/README.md)
  * [Authentication](api-specification/authentication.md)
  * [Standard Response Format](api-specification/standard-response-format.md)
  * [Signed Verdict](api-specification/signed-verification-result.md)
  * [Result and Error Codes](api-specification/result-and-error-codes.md)
  * [Calling AVG: curl Examples](api-specification/curl-examples.md)
  * [Do I Need the Service ID?](api-specification/do-i-need-the-service-id.md)
  * [From AVG 1.1.0 to 1.2.0](api-specification/migration-from-1-1-0.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
      grouping: by-tag
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: Zetrix-avg-agentic-wallet
    ```
* [Agent Wallet](agent-wallet/README.md)
  * [Apply for Verified Agent Cert](agent-wallet/apply-verified-agent-cert.md)
  * [Discover Services](agent-wallet/discover-services.md)
  * [Respond to Proof Request](agent-wallet/respond-to-proof-request.md)
  * [Owner Tool Permissions](agent-wallet/owner-tool-permissions.md)
  * [Owner Revokes a Credential](agent-wallet/owner-revokes.md)
* [Admin Portal](admin-portal/README.md)
  * [Roles and Permissions](admin-portal/roles-and-permissions.md)
  * [Login and Account Security](admin-portal/login-and-account-security.md)
  * [Client Accounts](admin-portal/client-accounts.md)
  * [User Management](admin-portal/user-management.md)
  * [Service Onboarding Application](admin-portal/service-onboarding-application.md)
  * [Approve or Reject Application](admin-portal/approve-or-reject-application.md)
  * [API Keys](admin-portal/api-keys-and-signing-secret.md)
  * [Suspend, Reactivate or Delist](admin-portal/suspend-reactivate-delist.md)
  * [Services and Verification Logs](admin-portal/services-and-verification-logs.md)
  * [Audit Trail](admin-portal/audit-trail.md)
* [Registry and Service Cert](registry/README.md)
  * [Zetrix Registry Listing](registry/zetrix-registry-and-openagenet.md)
  * [Service Cert](registry/service-cert.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
      grouping: by-tag
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: Zetrix-registry-public-api
    ```
* [AVG VC Templates](vc-templates.md)
* [Reference](reference/README.md)
  * [Glossary](reference/glossary.md)
  * [Non-Functional Requirements](reference/non-functional-requirements.md)
  * [Email Notifications](reference/email-notifications.md)
