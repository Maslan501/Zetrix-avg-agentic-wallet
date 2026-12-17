# AVG Flows

Every flow that touches the Agent Verification Gateway. The flows fall into two groups: the **main AVG flow** that runs on every agent call (challenge, answer, verify), and the **Zetrix Registry Admin to AVG** flows that set up and control a service.

## **Flow Index**

| Diagram                                                                        | Group        | What it shows                                                            |
| ------------------------------------------------------------------------------ | ------------ | ------------------------------------------------------------------------ |
| [AVG-01](avg-flows.md#avg-01-create-challenge)                                 | Main         | The service backend gets a challenge from AVG for the tool's risk tier.  |
| [AVG-02](avg-flows.md#avg-02-agent-answers-the-challenge)                      | Main         | The agent gets consent, builds the VP, signs the challenge hash and posts both to the service. |
| [AVG-03](avg-flows.md#avg-03-service-verifies-through-avg-and-checks-the-signed-verdict) | Main | The service sends the answer to AVG, gets a signed verdict and checks it. |
| [AVG-04](avg-flows.md#avg-04-approve-application-and-register-service-in-avg)  | Admin to AVG | Creates the Registry entry, then registers the service in AVG.           |
| [AVG-05](avg-flows.md#avg-05-update-a-live-service-in-avg)                     | Admin to AVG | Updates a live service in AVG.                                           |
| [AVG-06](avg-flows.md#avg-06-rotate-and-revoke-api-keys)                       | Admin to AVG | Rotates and revokes API keys (hosted AVG only).                          |
| [AVG-07](avg-flows.md#avg-07-suspend-reactivate-or-delist-a-service)           | Admin to AVG | Suspends, reactivates or delists a service.                              |
| [AVG-08](avg-flows.md#avg-08-publish-listing-in-the-zetrix-registry)          | Admin to AVG | Applies the change in the Zetrix Registry and updates the listing (AVG first only for suspend and delist). |
| [AVG-09](avg-flows.md#avg-09-issue-and-revoke-service-cert)                    | Admin to AVG | The Zetrix Registry issues, revokes and renews the Service Cert through MBI. |
| [AVG-10](avg-flows.md#avg-10-read-avg-verification-logs)                       | Admin to AVG | Reads the AVG verification logs.                                         |

***

## Main AVG Flow

### AVG-01 Create Challenge

When an agent calls a tool, the service backend asks AVG, with its API key, for a one-time challenge for the tool's risk tier. AVG checks the key, service status, chain, rate limit and that the request only narrows the tier's rules, then stores the challenge (5 minutes, one check; not signed). The service passes it to the agent unchanged, with the address of its own proof endpoint. See **Challenge** under [API Specification](../api-specification/README.md).

<figure><img src="../.gitbook/assets/avg-01-create-proof-request.svg" alt="AVG-01 Create challenge"><figcaption><p>AVG-01 Create challenge</p></figcaption></figure>

### AVG-02 Agent Answers the Challenge

The wallet trusts the challenge only if the service is in the Zetrix registry. It asks the owner before sharing identity claims, has MBI build the VP, signs the hash of the whole challenge with the agent key, and posts the VP and the proof to the service's proof endpoint. The agent never calls AVG. See [Respond to Proof Request](../agent-wallet/respond-to-proof-request.md).

<figure><img src="../.gitbook/assets/avg-02-respond-proof-request.svg" alt="AVG-02 Agent answers the challenge"><figcaption><p>AVG-02 Agent answers the challenge</p></figcaption></figure>

### AVG-03 Service Verifies Through AVG and Checks the Signed Verdict

The service backend sends AVG the challenge id and the agent's answer. AVG checks the proof of key possession, then the credentials against the Zetrix chain (MBI is not called), and answers in the same call with a verdict signed with its own key (ES256), ALLOW or DENY. The service checks the verdict with AVG's published keys before acting on it. On ALLOW it gives the agent a proof token, and the agent calls the tool again with it in the `PROOF-RESPONSE` header. See **Verification** under [API Specification](../api-specification/README.md) and [Signed Verdict](../api-specification/signed-verification-result.md).

<figure><img src="../.gitbook/assets/avg-03-verify-vp.svg" alt="AVG-03 Service verifies through AVG and checks the signed verdict"><figcaption><p>AVG-03 Service verifies through AVG and checks the signed verdict</p></figcaption></figure>

***

## Zetrix Registry Admin to AVG (Setup and Control)

### AVG-04 Approve Application and Register Service in AVG

After approval by an Approver and the Zetrix Super Admin sign-off, the Zetrix Registry Admin creates the Registry entry first; the Registry creates the did:zid and lists the service at once. Then AVG registers the service and returns the API key for a hosted AVG (shown once), while the Registry asks MBI for the Service Cert. If the Registry or AVG step fails, approval is not completed.

<figure><img src="../.gitbook/assets/avg-04-approve-register.svg" alt="AVG-04 Approve application and register service in AVG"><figcaption><p>AVG-04 Approve application and register service in AVG</p></figcaption></figure>

### AVG-05 Update a Live Service in AVG

An approved update changes the AVG registration while keeping the API key, secret and DIDs. AVG is updated first, then the Registry entry. A new Service Cert is issued only if the name or endpoint domain changed; the Registry issues the new cert.

<figure><img src="../.gitbook/assets/avg-05-update-live-service.svg" alt="AVG-05 Update a live service in AVG"><figcaption><p>AVG-05 Update a live service in AVG</p></figcaption></figure>

### AVG-06 Rotate and Revoke API Keys

Key rotation keeps the old key working for 24 hours; revocation takes effect in AVG within 60 seconds. A service on a Local AVG has no Zetrix API key. There is no signing secret: AVG signs verdicts with its own key.

<figure><img src="../.gitbook/assets/avg-06-api-keys-secret.svg" alt="AVG-06 Rotate and revoke API keys"><figcaption><p>AVG-06 Rotate and revoke API keys</p></figcaption></figure>

### AVG-07 Suspend, Reactivate or Delist a Service

Suspend and delist: AVG first, then the Registry entry (the Registry revokes the cert). Reactivate: Registry entry first (new cert), then AVG. If AVG fails on reactivate, the status is reactivation incomplete with Retry.

<figure><img src="../.gitbook/assets/avg-07-suspend-reactivate-delist.svg" alt="AVG-07 Suspend, reactivate or delist a service"><figcaption><p>AVG-07 Suspend, reactivate or delist a service</p></figcaption></figure>

### AVG-08 Publish Listing in the Zetrix Registry

The Zetrix listing is created with the entry. Only suspend and delist go to AVG first. See [Zetrix Registry Listing](../registry/zetrix-registry-and-openagenet.md).

<figure><img src="../.gitbook/assets/avg-08-registry-sync.svg" alt="AVG-08 Publish listing in the Zetrix Registry"><figcaption><p>AVG-08 Publish listing in the Zetrix Registry</p></figcaption></figure>

### AVG-09 Issue and Revoke Service Cert

The Zetrix Registry issues, revokes and renews Service Certs through MBI. If MBI fails to revoke, the service stays blocked in AVG (revoke failed, Retry). If the Registry is down during suspend, the status is suspend incomplete. See [Service Cert](../registry/service-cert.md).

<figure><img src="../.gitbook/assets/avg-09-service-cert.svg" alt="AVG-09 Issue and revoke Service Cert"><figcaption><p>AVG-09 Issue and revoke Service Cert</p></figcaption></figure>

### AVG-10 Read AVG Verification Logs

Zetrix Registry Admin users read logs within their organisation scope; services read their own logs through the AVG log API. Claim values are never stored. See **Logs** under [API Specification](../api-specification/README.md).

<figure><img src="../.gitbook/assets/avg-10-verification-logs.svg" alt="AVG-10 Read AVG verification logs"><figcaption><p>AVG-10 Read AVG verification logs</p></figcaption></figure>
