# From AVG 1.1.0 to 1.2.0

AVG 1.2.0 has **one flow, and only your service backend calls AVG**. The older AVG 1.1.0 flow, where the agent fetched a request from AVG and sent its proof to AVG, was removed. Its routes answer `404`.

| In AVG 1.1.0 | In AVG 1.2.0 |
| --- | --- |
| `POST /v1/proof-requests` or `POST /v1/verification/request` (service asks AVG for a request) | `POST /v1/challenge` with the `tier` (and `actionId`, `amount`, `destination` where the tier needs them) |
| The wallet fetches the request from AVG (`GET /v1/presentation/{id}`) | The wallet gets the challenge from **your service** (the `PROOF-REQUEST` header of your `401` answer) and never calls AVG |
| The agent sends its proof to AVG (`POST /v1/presentation/submit`, `/v1/presentation/abort`) | The agent posts its presentation and proof to **your proof endpoint**. Your backend sends them to AVG with `POST /v1/verify` |
| Result: `signed_result`, an HMAC over the result | Result: a **verdict**, a compact JWS signed with AVG's own key (ES256), returned in the `POST /v1/verify` answer |
| Per-service signing secret to check the HMAC | **No secret.** Check the verdict with the public keys at `GET /.well-known/jwks.json` |
| Callback to the service with `{ presentation_id, signed_result }` | None on a hosted AVG. On a Local AVG, optional: `{ challengeId, verdict }` |
| Envelope `{ success, object }` and `{ success: false, messages }` | Plain JSON: the resource itself, or `{ code, message, details? }` |
| Request ids `proofRequestId`, `presentation_id` | One id: `challengeId` (equal to the verdict's `jti`) |
| Twelve claim names of the Verified Agent Cert 1.1.0 (`agentName`, `agentPurpose`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate`, `ownerName`, `ownerId`, `ownerIdType`, `ownerPhoneNumber`, `dob`, `countryOfOrigin`) | Verified Agent Cert 2.0.0: the five claims `agentName`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate` are always shared. Owner details come from an Identity VC: `ownerIdType`, `issuingCountry`, `ownerName`, `documentNumber`, `dob`, `documentExpiryDate`, within the tier's ceiling and with the owner's consent. Basic cert: `agentName` only |
| Error codes `CREDENTIAL_NOT_ALLOWED`, `SIGNING_UNAVAILABLE`, `STATE_MISMATCH`, `UNKNOWN_REQUEST`, `REQUEST_EXPIRED`, `REQUEST_CLOSED` | Gone. Use the codes in [Result and Error Codes](result-and-error-codes.md) (for example `PROOF_REQUEST_NOT_FOUND` 404, `PROOF_REQUEST_EXPIRED` 410, `PROOF_REQUEST_ALREADY_USED` 422, `CHALLENGE_MISMATCH` 400) |
| Settings `AVG_LEGACY_FLOW`, `legacyFlow`, `AVG_SECRET_ENCRYPTION_KEY`, `AVG_LEGACY_*_TEMPLATE_ID`, `AVG_SERVICE_API_KEY`, `AVG_CALLBACK_SECRET` (operator) | Removed. A hosted AVG ignores them and logs one warning that names them. A Local AVG config file that still holds a removed key is refused at start |

**Steps to move a service**
1. Stop calling the old routes.
2. On each agent call: `POST /v1/challenge`; answer `401` with the challenge in `PROOF-REQUEST`.
3. At your proof endpoint: `POST /v1/verify` with `challengeId`, `presentation`, `proof`, `holderPublicKey`.
4. Check the verdict (signature, `iss`, `aud`, `exp`, `jti`, `actionId`, `tier`) and act on `decision`.
5. Delete the signing secret and the HMAC code.

See [Calling AVG: curl Examples](curl-examples.md) and [Do I need the service id?](do-i-need-the-service-id.md).
