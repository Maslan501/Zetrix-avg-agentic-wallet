# Calling AVG: curl Examples

All values are placeholders. `$AVG_URL` is `https://avg.myegdev2.com` (UAT) or `https://avg.zetrix.com` (production). **No service id anywhere.** See [Do I need the service id?](do-i-need-the-service-id.md).

## 1. Create a challenge (your backend)
```bash
curl -sS -X POST "$AVG_URL/v1/challenge" \
  -H "Authorization: Bearer $AVG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "tier": 3,
    "actionId": "<the UUID from the X401-ACTION-ID header>",
    "amount": { "value": "125.50", "currency": "MYR" },
    "serviceReference": "<your own reference>"
  }'
```
Tier 0 is just `-d '{ "tier": 0 }'` (no `actionId`). Fields: `tier` (required, 0 to 4), `actionId` (Tier 1 to 4), `credentials`, `claims`, `amount` (Tier 3 and 4), `destination` (Tier 4), `serviceReference`, `stateId`. **Any other field is refused** with `400 INVALID_REQUEST`.

Answer `201` (the stored challenge: pass it to the agent byte for byte; see [Standard Response Format](standard-response-format.md) for the full body):
```json
{ "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33", "nonce": "...", "createdAt": "2026-12-10T09:00:00.000Z", "expiresAt": "2026-12-10T09:05:00.000Z", "tier": 3, "actionId": "...", "credentials": [ ... ], "requestedClaims": [ ... ], "service": { "name": "...", "did": "did:zid:..." }, "amount": { "valued": true, "value": "125.50", "currency": "MYR" }, "destination": null, "ageCheck": null }
```

## 2. Send the agent's answer (your backend)
```bash
curl -sS -X POST "$AVG_URL/v1/verify" \
  -H "Authorization: Bearer $AVG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "challengeId": "<challengeId from step 1>",
    "presentation": { "...": "what the agent sent as its VP, unchanged" },
    "proof": "<the agent proof of key possession, a compact JWS>",
    "holderPublicKey": "<the agent public key as the wallet sent it>"
  }'
```
Exactly these four fields. No service id, no `aud`. A fifth field is ignored.

Answer `200`, ALLOW:
```json
{ "decision": "ALLOW", "reason": "VERIFIED", "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33", "verdict": "<header>.<payload>.<signature>" }
```
Answer `200`, DENY:
```json
{ "decision": "DENY", "reason": "CREDENTIAL_REVOKED", "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33", "verdict": "<header>.<payload>.<signature>" }
```
`decision` and `reason` repeat the verdict for convenience. **Act only on the checked verdict.**

## 3. The verdict (decoded payload)
| Claim | Meaning |
| --- | --- |
| `iss` | AVG's address. Compare with the address you call. |
| `aud` | Who the verdict is for: your service id (hosted) or the service name (Local). Compare only. |
| `jti`, `challengeId` | The challenge id. Both equal. Must be the challenge of this call. Use once. |
| `iat`, `exp` | Seconds since 1970 (UTC). Good for 5 minutes by default (30 seconds to 1 hour, set by the operator). |
| `decision`, `reason` | `ALLOW` and `VERIFIED`, or `DENY` and the reason code. |
| `actionId`, `tier` | Must be this call's (`actionId` is `null` for Tier 0). |
| `serviceDid` | The did:zid of your service. |
| `credentialLevel` | ALLOW: `basic` or `verified`. |
| `claims` | ALLOW: shared claims by credential (`verifiedAgentCert`, `basicAgentCert`, `nationalIdVc`, `passportVc`). Strings. |
| `agentDid`, `ownerDid`, `idIssuer` | ALLOW: the agent, its owner, the ID issuer. |
| `policyTerms`, `serviceVersion` | ALLOW, Tier 1 to 4: the owner's terms (JSON text) and the service version. |
| `missingClaims` | DENY `MISSING_CLAIMS` only. |
| `results` | One entry per credential: `VALID`, `INVALID` (with reason) or `NOT_CHECKED`. |
