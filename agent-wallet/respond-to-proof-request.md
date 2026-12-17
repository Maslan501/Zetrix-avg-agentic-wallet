# Respond to Proof Request

## **Identity Proof Function**

Checks the service, then answers its challenge with a selective-disclosure VP that shows only the requested claims, plus a proof that the agent holds its key.

**Description**

Steps 5 to 7 of the service call flow. The agent calls a tool. If the call needs a check and the agent has no valid proof token, the service replies `401` with a proof request. This is not an error: the agent must prove first.

Inside the wallet's proof tool, outside the AI model, the wallet:

1. checks the service and its Service Cert in the Zetrix Registry,
2. runs the pre-sign checks against the PolicyVC (protected calls),
3. gets the owner's consent where needed,
4. asks MBI to build **one** VP holding every VC needed,
5. signs a hash of the whole challenge,
6. posts the VP, the proof and its public key to the **service's** proof endpoint,
7. on ALLOW, calls the tool again with the proof token.

**The agent never calls AVG:** the service sends the answer to AVG and gets the [Signed Verdict](../api-specification/signed-verification-result.md).

{% hint style="info" %}
Owner consent here is about sharing identity claims. What the agent may do with the service's tools is set by the owner in [Owner Tool Permissions](owner-tool-permissions.md).
{% endhint %}

**Input**

The service answers the tool call with `401` and a `PROOF-REQUEST` header (base64url JSON). It carries no AVG address.

```json
{
    "x401Version": 2,
    "challenge": { "challengeId": "...", "nonce": "...", "createdAt": "...", "expiresAt": "...", "tier": 3, "actionId": "...", "credentials": [ ], "requestedClaims": [ ], "service": { "name": "...", "did": "did:zid:..." }, "amount": { }, "destination": null, "ageCheck": null },
    "proofEndpoint": "https://api.example.com/x401/proof"
}
```

| Type | Params | Description |
| --- | --- | --- |
| integer | `x401Version` | `2`. |
| object | `challenge` | The challenge **exactly as AVG returned it**, nested and unchanged: `challengeId`, `nonce`, `createdAt`, `expiresAt` (5 minutes, one check), `tier` (0 to 4), `actionId` (Request 2 only), `credentials` (the Agent Cert the tier accepts, an Identity VC if the tier needs one, and the PolicyVC for Tier 1 to 4), `requestedClaims`, `service` (name and did:zid), `amount` (Tier 3 and 4), `destination` (Tier 4), `ageCheck`. The agent signs a hash of this object, so no field may change. |
| string | `proofEndpoint` | Where the agent posts its answer. HTTPS, on the service's verified domain. |

{% hint style="info" %}
The challenge object is described under **Challenge** in [Standard Response Format](../api-specification/standard-response-format.md). Every tool call also carries the `actionId` in the `X401-ACTION-ID` header.
{% endhint %}

**actionId**

The wallet creates a unique `actionId` (UUID) for **every** tool call, including Tier 0 calls, before the pre-sign check. It sends it with the call in a request header. The same `actionId` goes into the Tier 4 approval question, the Request 2 challenge, AVG's verdict, the Wallet BE log and the service's action log, so any action can be traced end to end. A retry of the same call reuses the same `actionId`. A call with no `actionId` is refused (`ACTION_ID_MISSING`).

***

## **Business Rules**

**Check the Service First**

These checks run in the proof tool, outside the AI model, before any consent question or proof. On any failure, nothing is sent and no consent is asked.

| Check | Rule | Error |
| --- | --- | --- |
| Service listed | The service did:zid is listed and Active in the Zetrix Registry. | `SERVICE_NOT_LISTED` |
| Registry reachable | The Zetrix Registry and the Zetrix chain answer within 5 seconds. | `REGISTRY_UNAVAILABLE` |
| Service Cert valid | The Registry returns it with the listing; it was issued by the Zetrix issuer (trusted in TDS) with the Service Cert template; its signature is valid; its subject is the service did:zid in the challenge; it is in date and not revoked on the Zetrix chain. | `SERVICE_CERT_INVALID` |
| Verified endpoint | The URL the agent is calling is a verified endpoint in the Service Cert. | `ENDPOINT_NOT_VERIFIED` |
| Proof endpoint | `proofEndpoint` is HTTPS and on the same domain as the verified endpoints. | `PROOF_ENDPOINT_NOT_VERIFIED` |
| Within the service card | The tier is the tool's tier on the Registry card, and the credentials, ID issuers, ID types, issuing countries, claims and age check asked for are within that tier's settings in the Service Cert (the claim ceiling). This also applies to a Local AVG. | `CLAIMS_OVER_CEILING` |
| Not expired | `challenge.expiresAt` has not passed. | Challenge expired; no VP created. |
| Credentials held | The agent holds an Agent Cert from an issuer the tier accepts. For an identity tier, it also holds Identity VCs of an accepted ID type and issuing country that cover every requested claim. | `CREDENTIAL_NOT_HELD`: the agent tells the owner how to get a Verified Agent Cert, or which ID check the service accepts. |
| Own credentials valid | The agent's own Agent Cert is not expired or revoked. | Credential revoked or expired; no VP created. |

The wallet may keep a Service Cert until the Registry shows a new cert ID. It reads the revoked status on every check.

{% hint style="info" %}
**Known limitation:** the wallet relies on the URL the agent reports. A tricked AI model could report a different URL from the one it calls. In Phase 2 the wallet makes the call itself.
{% endhint %}


**Pre-Sign Checks** (Request 2, Tier 1 to 4)

Before signing a protected call, the wallet checks its PolicyVC for this service, outside the AI model:

| Check | Error |
| --- | --- |
| A PolicyVC for this service is held. | Nothing is sent; the agent asks the owner to set up this service first. |
| The PolicyVC is in date and not revoked. | `POLICY_BLOCKED` |
| The tool is enabled. | `POLICY_BLOCKED` |
| Each owner setting the wallet can check from the call is met, e.g. a pick-many list, the most per trade or the least per order. | `POLICY_BLOCKED` |
| Tier 4: the amount and destination match the challenge, and the owner said yes to this payout. | `APPROVAL_DECLINED` if the owner said no |

Out of policy: blocked in the wallet, nothing is sent to the service. The wallet does not check daily limits; the service does. See [Owner Tool Permissions](owner-tool-permissions.md).

**Consent Rules**

| Claim group | Claims | Owner consent |
| --- | --- | --- |
| Default (Basic) | `agentName` | Not asked |
| Default (Verified) | Every claim of the Verified Agent Cert: `agentName`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate`. It holds no personal data. | Not asked. Always shared. |
| Default (Identity VC) | `ownerIdType` | Not asked |
| Identity claims | Owner name, document number, date of birth, document expiry date, issuing country, and the age check | The owner must agree in chat, for this service. |

The consent question names the service using the name from the **Zetrix Registry**, never a name inside the challenge, and lists each claim. For example: _"QuickQuote Insurance API wants to see your name. Share it?"_

If the owner declines, no VP is created. The agent tells the service `DISCLOSURE_DECLINED`.

**Age Check**

{% hint style="warning" %}
The age check is **not available yet**: turning the date of birth into an age is not in Phase 1.5. The rules below describe how it will work.
{% endhint %}

| Rule | Detail |
| --- | --- |
| Asked as | `{claim: dob, predicate: ageOver, value: N}` |
| Which VC | An Identity VC that holds `dob` (National ID or Passport). |
| Local check first | The wallet checks locally that the owner meets the minimum age. If not, nothing is sent, the agent tells the owner (`AGE_CHECK_NOT_MET`) and tells the service `DISCLOSURE_DECLINED`, so the service does not learn the owner's age. |
| Consent | The question names the minimum age and says the date of birth is not shared. For example: _"Service X wants to check you are at least 18. Your date of birth is not shared. OK?"_ |
| Proof | MBI adds a range proof that `dob` is on or before the cutoff date. The VP never reveals `dob`. The verdict carries `ageOver<N>: true`. |

***

## **Building the Answer**

The wallet creates **one VP** holding every VC needed:

| VC | When |
| --- | --- |
| Agent Cert | Always. |
| Identity VC | When the tier asks for identity claims or the age check. With no personal claims asked, it is sent only when the tier sets accepted ID types, showing `ownerIdType` only. Each Identity VC goes with the Verified Agent Cert issued with it. |
| PolicyVC | Verified agent on a Request 2 call (Tier 1 to 4). The VP shows only the tier the service asks for. |

| Rule | Detail |
| --- | --- |
| Revealed claims | Requested claims only, plus each VC's default claims. If no claims are named, only the default claims are shown. |
| Document number | If `documentNumber` is shown, `ownerIdType` and `issuingCountry` are shown with it. |
| Issuing country | If the tier limits issuing countries, `issuingCountry` is always shown, after the owner agrees. |
| Which Identity VC | The fewest VCs that cover every requested claim; prefer the one the owner used last for this service. Never mix VCs with different `ownerDid` values. |
| Builder | 6a. The wallet asks MBI to create the VP with each VC's requested claims, the nonce and the audience (the service). 6b. The wallet signs the blob with the agent key through Wallet BE + HSM. 6c. The wallet submits the signed blob to MBI, which returns the VP. |
| Proof of key possession | 6d. The wallet signs a hash of the **whole** challenge, every field, through Wallet BE + HSM. The hash covers the nonce, service did:zid, tier, `actionId`, the credentials and claims asked for and, for Tier 4, the amount and destination. |
| Tier 4 amount and destination | The wallet takes them from the call it is about to make, not from the challenge. If they do not match the challenge, nothing is signed. |
| Challenge hash | SHA-256 (hex) of the RFC 8785 (JCS) canonical JSON of the whole challenge exactly as AVG issued it. |
| Proof format | A compact JWS (EdDSA) over `{"challenge": "<hash>", "holder": "<agent DID>"}`, signed with the agent key in the Wallet BE HSM. See [Authentication](../api-specification/authentication.md). |

***

## **Sending the Answer**

| Step | Rule |
| --- | --- |
| 7 | Post the VP, the proof of key possession, `holderPublicKey` (the public key of the agent DID) and the `challengeId` to `proofEndpoint`. Never with the tool call, never to AVG. The service passes all of them to AVG. |
| 8 | The service sends them to AVG and gets the signed verdict. |
| 9 | **ALLOW:** the service returns a proof token and when it expires. **DENY:** the service denies access with the reason. |
| 10 | The agent calls the tool again with a `PROOF-RESPONSE` header: `{"x401Version": 2, "challengeId": "...", "proofToken": "..."}`, and the same `X401-ACTION-ID`. The service checks its own token; it does not call AVG again. |

**Proof Tokens**

| Tier | Rule |
| --- | --- |
| Tier 0 | Reusable for Tier 0 tools until it expires: default 15 minutes (a service may set 5 to 30). Tied to the agent DID. It never allows a Tier 1 to 4 tool. |
| Tier 1 to 4 | Single use, tied to the agent DID and the `actionId`. Only for the same call that was checked (tool, amount, destination). Expires after 2 minutes. |

A reused, expired or non-matching token is refused (`PROOF_TOKEN_INVALID`). The agent starts again with a new challenge, using the **same** `actionId`.

***

## **Outcomes**

| Situation | Behaviour |
| --- | --- |
| Default claims only | VP built and sent without asking the owner. |
| Owner agrees | VP built with the consented claims and sent. |
| Owner declines | No VP created; agent tells the service `DISCLOSURE_DECLINED`. |
| Owner under the minimum age | Nothing sent (`AGE_CHECK_NOT_MET`); agent tells the service `DISCLOSURE_DECLINED`. |
| Any service check fails | No consent question, nothing sent. The agent tells the owner the reason. |
| Call outside the PolicyVC | Blocked before signing (`POLICY_BLOCKED`). Nothing sent. |
| ALLOW | Agent receives a proof token and calls the tool again with `PROOF-RESPONSE`. |
| Service gets a DENY `MISSING_CLAIMS` | Agent gets a new challenge from the service; the consent check runs again. An old VP is never changed. |
| Valid Tier 0 token held | Agent sends the token on the next Tier 0 call; no new challenge needed. |
| `PROOF_TOKEN_INVALID` | Agent gets a new challenge with the same `actionId`. |

See [Result and Error Codes](../api-specification/result-and-error-codes.md) for every code.

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-02-respond-proof-request.svg" alt="Agent answers the challenge"><figcaption><p>Agent answers the challenge</p></figcaption></figure>
