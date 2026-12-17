# Architecture

Phase 1.5 builds on three components (AVG, the Zetrix Registry Admin and the Zetrix registry) on top of the Zetrix identity stack, and adds Identity VCs, owner tool permissions (PolicyVC) and Onfido as an ID issuer behind ZVG.

<figure><img src="../.gitbook/assets/avg-architecture-phase1.svg" alt="Agent Verification Gateway Phase 1.5 system architecture"><figcaption><p>Agent Verification Gateway Phase 1.5 system architecture</p></figcaption></figure>

{% hint style="info" %}
Phase 1.5 checks the owner through ZVG with MyDigital ID or Onfido (National ID from Malaysia, or Passport). Every AVG sequence is drawn step by step in [AVG Flows](avg-flows.md).
{% endhint %}

## **Components**

| Component | Status | Role |
| --- | --- | --- |
| Agent (Zetrix Agentic Wallet) | Extended | The owner's calling agent. Holds a Verified Agent Cert and Identity VC per ID type and a PolicyVC per service, finds services, checks them before sharing, and answers a service's challenge by posting one VP and its proof to the service. It never calls AVG. Agent private keys stay in the Wallet BE HSM. |
| AVG (Agent Verification Gateway) | New | Called only by the service backend. Checks the service API key, issues challenges, verifies the agent's answer against the Zetrix chain, signs an ES256 verdict (ALLOW or DENY) and keeps 30-day logs. Hosted by Zetrix, or run as a Local AVG inside the service's network. |
| Zetrix Registry Admin | New | Web portal where registry controllers appointed by Zetrix onboard and manage services, and Zetrix oversees all services. |
| Zetrix Registry | New | Source of truth for approved, active services (keyed by service did:zid). Creates the service did:zid and asks MBI to issue, revoke and renew the Service Cert. |
| MBI VC Service | Existing, extended | Zetrix issuer of all Agent Certs, Identity VCs, PolicyVCs and Service Certs. Builds one VP holding several VCs, with selective disclosure, and, later, the age-check range proof (not available yet). Does not verify VPs. |
| SSIVC | Existing, extended | VC issuance backend. Runs the owner session with ZVG and asks MBI to issue the Verified Agent Cert and its Identity VC as a pair; handles replacement and revoke. Not involved in Service Certs. |
| ZVG | Existing, extended | Zetrix Verification Gateway. Checks the human owner through MyDigital ID or Onfido; the owner picks the ID issuer and document on ZVG. |
| Zetrix Chain | Existing | Holds issuer keys and credential status. AVG reads it during verification. |

## **Numbered Interactions**

**Getting an Agent Cert**

| Step | Interaction |
| --- | --- |
| 1a | Verified: agent asks SSIVC and sends the owner the ZVG link; the owner is checked with MyDigital ID or Onfido; SSIVC asks MBI to issue the Verified Agent Cert and Identity VC together. The issuer is always Zetrix (MBI). |
| 1b | Basic: agent asks MBI directly, with no owner check. A Basic Agent Cert works at Tier 0 only. |
| 2 | Agent downloads its credentials from MBI. For each service it uses, the owner sets tool permissions and MBI issues a PolicyVC. |

**Service setup (once)**

| Step | Interaction |
| --- | --- |
| S1 | Submitter submits the service; Approver or Client Admin approves it; a Zetrix Super Admin signs it off. |
| S2 | Zetrix Registry Admin creates the Registry entry; the Registry creates the service did:zid. The service is listed at once. |
| S3 | The AVG API key is issued to the service. |
| S4 | The Zetrix Registry asks MBI to issue the Service Cert. S3 and S4 run at the same time. |

**Calling a service**

| Step | Interaction |
| --- | --- |
| 3 | Agent calls a tool of the service (API, MCP or A2A). |
| 4 | Service backend asks AVG for a challenge for the tool's risk tier, using its API key. |
| 5 | Service passes the challenge to the agent unchanged, with the address of its own proof endpoint (`PROOF-REQUEST` header in an x401 answer). |
| 6 | Agent has MBI build the VP and signs the hash of the whole challenge. |
| 7 | Agent posts the VP and its proof to the service's proof endpoint. |
| 8 | Service sends AVG the challenge id and what the agent sent. |
| 8a | AVG reads issuer keys, VC status and credential templates on the Zetrix chain. |
| 8b | AVG answers in the same call with a verdict signed with its own key (ES256), ALLOW or DENY. |
| 8c | Service checks the verdict with AVG's published keys (JWKS). On ALLOW it gives the agent a proof token, and the agent calls the tool again with it. |

## **Design Principles**

* **AVG is central in Phase 1.** Zetrix hosts AVG for every service, so Zetrix can see which agent checked with which service. Logs are kept 30 days without claim values. A service can instead run a Local AVG inside its own network, with the same calls.
* **MBI is not part of verification.** AVG needs only the Zetrix chain to verify, which also makes a Local AVG possible.
* **The agent never calls AVG.** Only the service backend does, so the service decides when to check and holds the only API key.
* **No shared secret.** AVG signs verdicts with its own key and publishes the public keys; the service needs no signing secret.
* **Trust changes first.** Suspend, delist and key revoke reach AVG within 60 seconds. AVG is updated first, then the Zetrix Registry entry (the Registry revokes the Service Cert and updates the listing).
