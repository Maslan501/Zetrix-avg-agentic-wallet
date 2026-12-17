---
description: >-
  Agent Verification Gateway (AVG): verify that an AI agent belongs to a real,
  verified owner before you serve it.
---

# Overview

{% hint style="info" %}
This documentation describes **AVG 1.2.0 (Phase 1.5)**.
{% endhint %}

The Zetrix Agent Verification Gateway (AVG) is a secure, client-facing verification service that lets websites, APIs, agents and MCP servers confirm the identity of an AI agent before serving it. An agent proves who it is by presenting its **Agent Cert**, a Verifiable Credential (VC) issued by Zetrix through the Malaysia Blockchain Infrastructure VC Service (MBI). The service sends that proof to AVG, which checks it against the Zetrix chain and answers with a verdict signed with AVG's own key, which the service can check.

AVG is part of the **Agentic Zetrix Wallet** programme. Phase 1.5 covers agent identity and Identity VCs through ZVG with MyDigital ID or Onfido, owner tool permissions per service (PolicyVC), service verification through AVG, and service onboarding by registry controllers through the new Zetrix Registry Admin. Approved services are listed in the Zetrix registry.

## **Functional Scope**

AVG and its supporting components provide the following functions:

| Function | Description |
| --- | --- |
| Create Challenge | A service backend asks AVG, using its API key, for a single-use challenge for the tool's risk tier (0 to 4). |
| Verify Agent Answer | The service sends AVG the agent's Verifiable Presentation (VP) and proof of key possession. AVG verifies them itself, using issuer keys, VC status and credential templates on the Zetrix chain. |
| Signed Verdict | AVG answers the service in the same call with an ES256-signed verdict, ALLOW or DENY. The service checks it with AVG's published keys. |
| Verification Logs | Every verification and refused call is logged for 30 days, without claim values. |
| Service Onboarding | Registry controllers onboard, approve, suspend and delist services through the Zetrix Registry Admin (maker / checker). |
| Service Discovery | Agents search the Zetrix registry for approved services and see up front which credential and claims each one asks for. |
| Service Cert | Each approved service receives a did:zid Service Cert naming the registry controller that approved it, with its verified endpoints and tier settings. |
| Identity VCs | A Verified Agent Cert holds no personal data. The owner's identity details are in a National ID VC or Passport VC issued with it, and are shared only with consent. |
| Owner Tool Permissions | The owner enables each tool per service and sets its limits; the wallet holds them as a PolicyVC, and the service enforces them. |
| Owner Revoke | The owner revokes an Agent Cert or Identity VC from chat. |

## **Role in the ZID Ecosystem**

* **Trust Gateway:** Sits between services and agents, so services never integrate with MBI or register as an MBI verifier for each VC template.
* **Verifier:** Verifies agent VPs directly against the Zetrix chain. MBI only creates the VP; it is not part of the check. The agent never calls AVG; only the service backend does.
* **Privacy Layer:** Services receive only the claims the tool's tier allows and they were approved for, and only after the owner consents to identity claims.
* **Registry Anchor:** Only services approved through the Zetrix Registry Admin can create challenges and appear in the Zetrix registry.

## **Benefits**

* **One Integration:** A service integrates once with AVG over REST using an API key, regardless of which Agent Cert template is presented.
* **Replay Protection:** Every challenge carries a one-time nonce (at least 128-bit), expires after 5 minutes and works once. The agent signs a hash of the whole challenge.
* **Tamper-Evident Verdicts:** Verdicts are signed with AVG's own key (ES256) and checked with its published keys. No shared secret to store or rotate.
* **Fail Closed:** AVG never answers ALLOW unless every check passes and the Zetrix chain was readable. No verdict means no pass.
* **Data Minimisation:** Logs never hold claim values, holder DIDs are masked, and personal claims need written justification at onboarding.

## **Who Should Read This**

| Audience | Start here |
| --- | --- |
| Service developers integrating AVG | [Service Integration Quickstart](getting-started/integration-quickstart.md), [API Specification](api-specification/README.md) |
| Agent wallet developers | [Agent Wallet](agent-wallet/README.md) |
| Registry controller staff | [Registry and Service Cert](registry/README.md) |
| Zetrix operations | [Registry and Service Cert](registry/README.md) |

## **Phase 1.5 Scope Notes**

* Owner identity check is through ZVG with MyDigital ID or Onfido (National ID from Malaysia, or Passport). An agent holds at most one Verified Agent Cert and Identity VC pair per ID type.
* The Basic Agent Cert works at Tier 0 only. Tiers 1 to 4 need a Verified Agent Cert.
* AVG verifies Zetrix-issued credentials only. CAICT-issued credentials are not supported.
* Agent Cert and PolicyVC issuance and service checks are free in Phase 1.5.
* An ALLOW verdict proves agent identity and carries the owner's settings for the tool's tier. The service enforces those settings and decides whether to serve the call.
