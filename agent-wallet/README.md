# Agent Wallet

The calling agent uses the **Zetrix Agentic Wallet** (MCP) to hold its Agent Cert and Identity VCs, find services, set the owner's tool permissions and answer a service's challenge. The agent never calls AVG. Agent private keys never leave the Wallet BE HSM; the wallet only requests signatures.

| Page | Description |
| --- | --- |
| [Apply for Verified Agent Cert](apply-verified-agent-cert.md) | Get a Verified Agent Cert and an Identity VC as a pair, through ZVG with MyDigital ID or Onfido. Replace a pair or add another document. |
| [Discover Services](discover-services.md) | Search the Zetrix registry for approved services, their tools, tiers and what each tier needs. |
| [Owner Tool Permissions](owner-tool-permissions.md) | The owner enables tools and sets limits per service; the wallet holds them in a PolicyVC. |
| [Respond to Proof Request](respond-to-proof-request.md) | Check the challenge, get owner consent, create a selective-disclosure VP, sign the challenge hash and post both to the service. |
| [Owner Revokes a Credential](owner-revokes.md) | The owner revokes an Agent Cert or Identity VC from chat. |

## **Agent Cert Types**

| Agent Cert | Owner check | Claims held | Tiers |
| --- | --- | --- | --- |
| Basic Agent Cert 2.0.0 | None (self-declared) | `agentName` only | Tier 0 only |
| Verified Agent Cert 2.0.0 | Owner verified through ZVG with MyDigital ID or Onfido | Five default claims: `agentName`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate`. Also holds `ownerDid` (in AVG's verdict, not a claim). **No personal data.** | Tier 0 to 4 |

A Verified Agent Cert is always issued with an **Identity VC** (National ID VC or Passport VC). The Identity VC holds the owner's personal claims (`ownerName`, `documentNumber`, `dob`, `issuingCountry`, `documentExpiryDate`), which are shared only with the owner's consent. An agent holds at most one pair per ID type.

Full field definitions are in [AVG VC Templates](../vc-templates.md).
