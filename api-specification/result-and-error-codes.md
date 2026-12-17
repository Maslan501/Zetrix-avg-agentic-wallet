# Result and Error Codes

AVG says "no" in two ways:

| Kind | What you get | Challenge |
| --- | --- | --- |
| **Signed DENY** | `200` from `POST /v1/verify` with a verdict whose `decision` is `DENY` and whose `reason` is one of the DENY reasons below. The agent answered, and what it showed is not good enough. | Used up |
| **Error, no verdict** | An HTTP error with a `code`. Nothing is signed. | Depends on the code (see below) |

Read the HTTP status first and the `code` second. Act on the `code`, never on the `message` text.

## DENY Reasons (Signed Verdict)

| Reason | Meaning | What to do |
| --- | --- | --- |
| UNTRUSTED\_ISSUER | A credential was not issued by the issuer AVG trusts for its template. | Agent needs credentials from Zetrix (MBI). |
| CREDENTIAL\_EXPIRED | A credential is past its expiry. | Owner renews it. |
| CREDENTIAL\_REVOKED | A credential is revoked on the Zetrix chain. | Owner contacts Zetrix support; a new credential is needed. |
| CREDENTIAL\_TYPE\_MISMATCH | The Agent Cert level is not one the challenge accepts (for example Basic where Verified only is required), or a credential is of the wrong type. | Owner gets the needed Agent Cert, or the service accepts the level. |
| ID\_ISSUER\_NOT\_ACCEPTED | The Verified Agent Cert's ID issuer (`evidenceProvider`) is not one the challenge accepts. | Owner verifies with an accepted ID issuer. |
| MISSING\_CLAIMS | Something asked for was not shown. `missingClaims` lists it: a claim, `ownerIdType`, `ownerDid`, or `ageOver<N>`. | Agent answers a new challenge with the missing items. |
| CLAIMS\_NOT\_ALLOWED | The presentation shows a claim the challenge did not ask for. | Agent shows only the requested claims. |
| CREDENTIAL\_OWNER\_MISMATCH | A credential was not issued to the key holder, or does not show the same `ownerDid` as the Agent Cert. Judged first, so a cert of another agent reveals nothing else. | Refuse; the credentials do not belong to this agent. |
| NO\_VALID\_IDENTITY\_VC | The tier needs an Identity VC and none is valid (missing, revoked, expired, untrusted, or not issued with this Verified Agent Cert). | Owner gets a valid National ID VC or Passport VC. |
| NO\_VALID\_POLICY\_VC | Tier 1 to 4: no valid PolicyVC for this service (missing, more than one, wrong service, not in date, revoked, or without the terms of this tier). | Owner sets up the agent's settings for this service. |

## Error Codes (No Verdict)

| Code | Status | Meaning | Challenge |
| --- | --- | --- | --- |
| INVALID\_REQUEST | 400 | The body is not valid; `details.fields` names the fields. Also a body that is not valid JSON. | Not made / not used |
| ACTION\_ID\_MISSING | 400 | A Tier 1 to 4 challenge without an `actionId`. | Not made |
| CLAIMS\_NOT\_ALLOWED | 400 | Claims over the tier's ceiling or not approved for this service (`details.claims`). | Not made |
| CREDENTIAL\_REQUIREMENT\_TOO\_LOW | 400 | The request asks for a wider Agent Cert than the tier accepts. | Not made |
| IDENTITY\_REQUIREMENT\_NOT\_ALLOWED | 400 | ID types or issuing countries wider than the tier. | Not made |
| CHALLENGE\_MISMATCH | 400 | The agent's proof was not made for this challenge. | **Stays open**; the fifth failed attempt closes it |
| PROOF\_INVALID | 400 | The proof of key possession, the presentation or the Agent Cert's own proof does not verify, or the range proof is not this challenge's age check. | **Stays open**; the fifth failed attempt closes it |
| INVALID\_API\_KEY | 401 | API key missing, unknown, revoked or expired, or the service was delisted. | — |
| SERVICE\_SUSPENDED | 403 | The service is Suspended. | — |
| PROOF\_REQUEST\_NOT\_OWNED | 403 | The challenge belongs to another service. | — |
| PROOF\_REQUEST\_NOT\_FOUND | 404 | No such challenge. Ask for a new one. | — |
| NOT\_FOUND | 404 | `GET /.well-known/jwks.json` while verdicts are not enabled on this AVG. | — |
| PROOF\_REQUEST\_EXPIRED | 410 | The challenge is older than 5 minutes. Ask for a new one. | Expired |
| PROOF\_REQUEST\_ALREADY\_USED | 422 | The challenge already has a verdict, or was closed after 5 failed attempts. Ask for a new one. | Used |
| RATE\_LIMITED | 429 | Over the per-service or per-address limit. Wait `Retry-After` seconds. | — |
| INTERNAL\_ERROR | 500 | An unplanned failure. Treat as a refusal; if the retry gets `422`, ask for a new challenge. | May be used |
| VERIFIER\_UNAVAILABLE | 503 | AVG cannot read the Zetrix chain, issuer keys, a credential template or the trust contract, or the age check could not be checked. `Retry-After` given. | **Stays open**: send the same call again |
| VERDICT\_SIGNING\_UNAVAILABLE | 503 | This AVG has no verdict signing key. Operator must fix it. | Not used |
| TIER\_POLICY\_UNAVAILABLE | 503 | This AVG has no requirements set up for the tier. Operator must fix it. | Not made |
| BASIC\_NOT\_CONFIGURED / VERIFIED\_NOT\_CONFIGURED | 503 | The tier accepts that Agent Cert but this AVG has no template id for it. Operator must fix it. | Not made |
| SERVICE\_DID\_NOT\_SET | 503 | Local AVG only: it does not know the service's did:zid. | Not made |

`413` (body over 5 MB), `415` (no `Content-Type: application/json`) and an unknown path (`404`) come from the web framework in its own shape. See [Standard Response Format](standard-response-format.md).

## Log-Only Codes

| Code | Meaning |
| --- | --- |
| DISCLOSURE\_DECLINED | The owner declined to share the requested claims. Seen only in the log. |
| CALLBACK\_FAILED | Legacy flow only: the callback to the service failed after 3 retries. |

## Wallet Codes

Raised by the Zetrix Agentic Wallet before anything reaches AVG.

| Code | Meaning |
| --- | --- |
| CREDENTIAL\_NOT\_HELD | The agent has no credential of the required type. |
| PROOF\_REQUEST\_NOT\_TRUSTED | The service is not in the Zetrix registry. |

## Legacy Flow Codes

Only while the deprecated legacy flow is switched on: `CREDENTIAL_NOT_ALLOWED` (400), `SIGNING_UNAVAILABLE` (503, no active signing secret) and `STATE_MISMATCH` (403). On a Local AVG also `UNKNOWN_REQUEST` (404), `REQUEST_EXPIRED` (410) and `REQUEST_CLOSED` (410 or 422). The legacy calls return the DENY reasons above as `400` or `403` errors.
