# Respond to Proof Request

## **Identity Proof Function**

Answers a service's challenge with a selective-disclosure VP that shows only the requested claims, plus a proof that the agent holds its key.

**Description**

Steps 5 to 7 of the service call flow. The agent receives the challenge from the service, checks the service against the Zetrix registry, gets the owner's consent where needed, asks MBI to build the VP, signs the hash of the whole challenge, and posts the VP and the proof to the **service's** proof endpoint. **The agent never calls AVG:** the service sends the answer to AVG and gets the signed verdict.

{% hint style="info" %}
Owner consent here is about sharing identity claims. What the agent may do for the owner at a service is set in the owner's PolicyVC for that service.
{% endhint %}

**Input**

The challenge as returned by `POST /v1/challenge` (see **Challenge** under [API Specification](../api-specification/README.md)), passed on unchanged by the service in the `PROOF-REQUEST` header, with the address of the service's proof endpoint:

| Type            | Params            | Description |
| --------------- | ----------------- | ----------- |
| string          | `challengeId`     | Challenge ID. |
| string          | `nonce`           | One-time value (at least 128-bit). |
| string          | `createdAt` / `expiresAt` | Valid for 5 minutes, one check. |
| integer         | `tier`            | Risk tier of the tool: 0 to 4. |
| string          | `actionId`        | The wallet's id for this call (Tier 1 to 4), else `null`. |
| array of object | `credentials`     | What to show, in order: the Agent Cert (accepted levels, template IDs, accepted ID issuers), an Identity VC if the tier needs one (ID types, issuing countries), and the PolicyVC (Tier 1 to 4). |
| array of string | `requestedClaims` | Claims to show. |
| object          | `service`         | Service name and did:zid. |
| object          | `amount` / `destination` | Tier 3 and 4 spend calls: the amount, and for Tier 4 the destination. |
| object          | `ageCheck`        | The minimum age to prove, if the tier has one. |

**Pre-Checks** (before consent or VP creation)

| Check            | Rule | Error |
| ---------------- | ---- | ----- |
| Service trusted  | Service did:zid is listed in the Zetrix registry. | `PROOF_REQUEST_NOT_TRUSTED`: no consent asked, no VP created. |
| Not expired      | `expiresAt` has not passed. | `PROOF_REQUEST_EXPIRED` |
| Credentials held | Agent holds an accepted Agent Cert, and the Identity VC and PolicyVC if asked. | `CREDENTIAL_NOT_HELD`: agent explains how to get what is missing. |
| Credentials valid | Not expired and not revoked. | `CREDENTIAL_EXPIRED` / `CREDENTIAL_REVOKED` |

**Consent Rules**

| Claim group | Claims | Owner consent |
| --- | --- | --- |
| Default (Basic) | `agentName` | Not asked |
| Default (Verified) | `agentName`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate` | Not asked. Always shared. |
| Identity claims | Claims from the Identity VC (National ID VC or Passport VC), and the age check | Owner must agree in chat for this service, every time (no saved consent in Phase 1). |

The consent question names the service using the name on its **Zetrix registry service card**, never the name inside the challenge, for example: _"QuickQuote Insurance API wants to see your name. Share it?"_

**Building the Answer**

| Rule | Detail |
| --- | --- |
| Revealed claims | Requested claims only. A claim the challenge did not ask for makes AVG answer DENY `CLAIMS_NOT_ALLOWED`. |
| `ownerDid` | A Verified Agent Cert always shows its `ownerDid`, and every other credential must show the same one. |
| Identity VC | Always shows `ownerIdType`. |
| Age check | Proven with a range proof; the date of birth is never shown. |
| Builder | MBI VP create API (existing). |
| Challenge hash | SHA-256 (hex) of the RFC 8785 (JCS) canonical JSON of the **whole** challenge exactly as received. |
| Proof of key possession | A compact JWS (EdDSA) over `{"challenge": "<hash>", "holder": "<agent DID>"}`, signed with the agent key in the Wallet BE HSM. |

**Sending the Answer**

| Step | Rule |
| --- | --- |
| 7 | Post `presentation` (the VP), `proof` and `holderPublicKey` to the service's proof endpoint, never to AVG. |
| 8 | The service sends them to AVG and receives the signed verdict. The agent does not see or forward a result. |

**Outcomes**

| Situation | Behaviour |
| --- | --- |
| Default claims only | VP built and sent without asking the owner. |
| Owner agrees | VP built with the consented claims and sent. |
| Owner declines | No VP created; agent tells the service `DISCLOSURE_DECLINED`. |
| Service gets a DENY `MISSING_CLAIMS` | Agent needs a new challenge from the service; the consent check runs again. An old VP is never changed. |

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-02-respond-proof-request.svg" alt="Agent answers the challenge"><figcaption><p>Agent answers the challenge</p></figcaption></figure>
