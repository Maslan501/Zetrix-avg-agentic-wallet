# Glossary

| Term | Definition |
| --- | --- |
| Owner | The person who owns an AI agent. |
| Calling Agent | The owner's personal agent (e.g. running in AvatarClaw) that calls other services, using the Zetrix Agentic Wallet MCP. |
| Service | A third-party agent, website, API or MCP server that an agent calls and that checks the agent's identity through AVG. |
| Agent Cert | The agent's identity credential (also AgentCert). Basic = self-declared, no owner check. Verified = owner checked by an identity source. |
| VC / VP | Verifiable Credential (issued, held in the wallet) / Verifiable Presentation (created from a VC to show selected claims with proof). |
| AVG | Agent Verification Gateway. The gateway services integrate with using an API key. Called only by the service backend. Issues challenges and verifies the agent's answer itself, using issuer keys and VC status on the Zetrix chain, then signs a verdict. |
| MBI | Malaysia Blockchain Infrastructure VC Service. Zetrix issuer of all Agent Certs and Service Certs; also creates VPs for the agent. Does not verify VPs. |
| Zetrix Issuer Platform | Zetrix's issuer portal where VC templates are set up and where Zetrix revokes an Agent Cert when needed. |
| SSIVC | The VC issuer backend (myid backend). Runs the owner session with ZVG, asks MBI to issue the Verified Agent Cert. Not involved in Service Certs. |
| ZVG | Zetrix Verification Gateway. Identity provider only: checks the human owner (Phase 1: MyDigital ID). |
| Zetrix Registry Admin | Web portal where registry controllers onboard and manage services and Zetrix oversees them. |
| Registry controller (client) | An organisation appointed by Zetrix that onboards services into the Zetrix registry and takes responsibility for them. |
| OpenAgenet (OAN) | Agent and service discovery network owned by CAICT. Zetrix runs its own independent registry. |
| CAICT | China Academy of Information and Communications Technology. Partner; owns OpenAgenet. |
| Challenge | A short-lived, single-use request made by AVG for one agent call, telling the agent which credentials and claims to show. The agent signs a hash of the whole challenge. Formerly "proof request". |
| Risk tier | How risky the tool an agent calls is: 0 Public view, 1 Account view, 2 Account change, 3 Transact, 4 Irreversible. Decides what the challenge asks for. |
| actionId | The wallet's id for one agent call (Tier 1 to 4). Returned in the verdict so the service can tie it to the call. |
| Identity VC | A National ID VC or Passport VC issued with the Verified Agent Cert. Holds the identity claims a tier can ask for. |
| PolicyVC | A credential holding the owner's settings for one service: the terms of each tier (which tools, with which limits). Needed at Tier 1 to 4. |
| Verdict | AVG's answer to a verification: ALLOW or DENY, signed with AVG's own key (ES256 JWS). Checked with the keys at `/.well-known/jwks.json`. |
| Local AVG | An AVG run inside a service's own network, with the same calls as the hosted AVG and no API key. |
| Nonce | A random one-time value (at least 128-bit) in the challenge, so a copied answer cannot be reused. |
| x401 | Header-based exchange between agent and service used for identity proof: the service answers `401` with the challenge in the `PROOF-REQUEST` header. |
| x402 | Payment-required handling used for Agent Cert fees (zero-value in Phase 1). |
| JWKS | JSON Web Key Set: the public keys AVG publishes at `/.well-known/jwks.json` to check verdicts. |
| did:zid | Zetrix DID method (blockchain-based identifier, resolved on the Zetrix chain). |
| did:oan | OpenAgenet DID method: `did:oan:<routing code>:<suffix>`. |
| Service Cert | A did:zid VC issued by MBI, at the Zetrix Registry's request, to an approved service, naming the registry controller as approver. |
| Service DID vs Service Cert | Service DID (did:zid) is the service identity. Service Cert is a VC showing it was approved by a registry controller. |
| Required credential | Which Agent Cert a service accepts: Basic only, Verified only, or Basic or Verified. Set at onboarding. |
| Assurance level | How strong the owner identity check was. Set by Zetrix per identity source. MyDigital ID = HIGH. |
| Client Admin / Maker / Checker / Viewer | Registry controller roles in the Zetrix Registry Admin. |
| Zetrix Super Admin / Zetrix Ops | Zetrix roles in the Zetrix Registry Admin. |
