# End-to-End Flow

Phase 1 end to end: an owner gets a Verified Agent Cert, a service is onboarded, and the agent is verified when it calls the service.

<figure><img src="../.gitbook/assets/avg-happy-path.png" alt="Phase 1 end-to-end flow"><figcaption><p>Phase 1 end-to-end flow</p></figcaption></figure>

***

## Operational Flow 1: Owner Gets a Verified Agent Cert

The owner asks their agent for a Verified Agent Cert, confirms ownership in the MyDigital ID app through ZVG, and MBI issues the cert to the agent's public key.

<figure><img src="../.gitbook/assets/flow-e2e-1-agent-cert.png" alt="Owner gets a Verified Agent Cert"><figcaption><p>Operational Flow 1: Owner gets a Verified Agent Cert (ZVG)</p></figcaption></figure>

See [Apply for Verified Agent Cert](../agent-wallet/apply-verified-agent-cert.md).

***

## Operational Flow 2: Service Onboarding to Go-Live

A registry controller Maker submits the service with domain proof and documents. A different Checker or Client Admin approves it. On approval the service gets its Zetrix Registry entry and did:zid (listed at once), is registered in AVG and gets its API key and signing secret. The Registry asks MBI for the Service Cert.

<figure><img src="../.gitbook/assets/flow-e2e-2-service-onboarding.png" alt="Service onboarding to go-live"><figcaption><p>Operational Flow 2: Service onboarding to go-live</p></figcaption></figure>

***

## Operational Flow 3: Agent Calls a Service

The agent calls a tool of the service. The service backend gets a challenge from AVG and passes it to the agent. The agent creates a selective-disclosure VP, signs the challenge hash and posts both to the service's proof endpoint. The service sends them to AVG, gets a signed verdict back in the same call, checks it with AVG's keys and serves the call on ALLOW.

<figure><img src="../.gitbook/assets/flow-e2e-3-agent-calls-service.png" alt="Agent calls a service"><figcaption><p>Operational Flow 3: Agent calls a service</p></figcaption></figure>

See **Challenge** and **Verification** under [API Specification](../api-specification/README.md), and [Signed Verdict](../api-specification/signed-verification-result.md).
