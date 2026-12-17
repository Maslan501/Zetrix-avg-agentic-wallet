# End-to-End Flow

Phase 1.5 end to end: the owner gets a Verified Agent Cert and Identity VC, a service is onboarded with its tool tiers and Zetrix Super Admin sign-off, the service checks the agent with AVG behind the scenes when the agent calls it, and the agent uses the service's tools within the owner's tool permissions.

<figure><img src="../.gitbook/assets/prd154-end-to-end.png" alt="Phase 1.5 end-to-end flow"><figcaption><p>Phase 1.5 end-to-end flow: a verified agent uses a service</p></figcaption></figure>

***

## Operational Flow 1: Owner Gets a Verified Agent Cert and Identity VC

The owner asks their agent for a Verified Agent Cert, or to add a document. The agent sends the owner a ZVG link, and the owner picks MyDigital ID or Onfido and the document on ZVG. When the check passes, SSIVC asks MBI to issue a Verified Agent Cert (no personal data) and its Identity VC (National ID VC or Passport VC) as a pair, both or none, with the same `ownerDid`.

<figure><img src="../.gitbook/assets/prd154-flow-1-agent-cert.png" alt="Owner gets a Verified Agent Cert and Identity VC"><figcaption><p>Operational Flow 1: Owner gets a Verified Agent Cert and Identity VC (ZVG)</p></figcaption></figure>

See [Apply for Verified Agent Cert](../agent-wallet/apply-verified-agent-cert.md).

***

## Operational Flow 2: Service Onboarding to Go-Live

A registry controller Submitter creates the application: documents, verified endpoints, the tool list with endpoint paths, tiers and owner settings, the per-tier settings, and Hosted or Local AVG. A different Approver or Client Admin approves it, and a Zetrix Super Admin signs it off. The service then gets its Zetrix Registry entry and did:zid (listed at once), is registered in AVG (API key for a hosted AVG), and the Registry asks MBI for the Service Cert. The service integrates with the integration spec and SDK and tests in the sandbox before go-live.

<figure><img src="../.gitbook/assets/prd154-flow-2-service-onboarding.png" alt="Service onboarding to go-live"><figcaption><p>Operational Flow 2: Service onboarding to go-live</p></figcaption></figure>

***

## Operational Flow 3: Agent Calls a Service

The agent calls a tool of the service with a new `actionId`. With no proof token, the service backend gets a challenge from AVG and answers with a proof request. The agent checks the service, the Service Cert, the endpoint and the proof endpoint, asks the owner for any identity claims, runs its pre-sign checks on the PolicyVC, and posts one VP and its proof to the service's proof endpoint. The service sends them to AVG and gets a signed verdict back in the same call. On ALLOW, within its tier rules and the PolicyVC terms, the service gives a proof token; the agent calls again with it and the action runs once per `actionId`.

<figure><img src="../.gitbook/assets/prd154-flow-3-agent-calls-service.png" alt="Agent calls a service"><figcaption><p>Operational Flow 3: Agent calls a service</p></figcaption></figure>

See **Challenge** and **Verification** under [API Specification](../api-specification/README.md), and [Signed Verdict](../api-specification/signed-verification-result.md).
