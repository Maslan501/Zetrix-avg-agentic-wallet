# Signed Verdict

Every `POST /v1/verify` that reaches a decision answers with a **verdict signed with AVG's own key**: ALLOW or DENY. The service gets it in the same call. There is no HMAC result and no shared signing secret: the signed verdict is the only answer to trust.

## **Response of `POST /v1/verify`**

```json
{
    "decision": "ALLOW",
    "reason": "VERIFIED",
    "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33",
    "verdict": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImF2Zy12ZXJkaWN0K2p3dCIsImtpZCI6Ii4uLiJ9.eyJ...In0.c2ln..."
}
```

| Type | Params | Description |
| --- | --- | --- |
| string | `decision` | `ALLOW` or `DENY`. Repeats the verdict; **rely on the signed verdict**, not on this field. |
| string | `reason` | `VERIFIED` for an ALLOW, else the reason code. Repeats the verdict. |
| string | `challengeId` | The challenge this verdict is for. |
| string | `verdict` | The signed verdict: a compact JWS (`header.payload.signature`). |

The JWS header is `{"alg": "ES256", "typ": "avg-verdict+jwt", "kid": "<key id>"}`. The signature is the 64 bytes `r || s` (RFC 7518), so most JOSE libraries check it as it is.

***

## **Verdict Payload**

```json
{
    "iss": "https://avg.zetrix.com",
    "aud": "svc_6a1d0c5e-2b7f-4f0e-9d3a-5e8c1b7a4f20",
    "jti": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33",
    "iat": 1796889600,
    "exp": 1796889900,
    "decision": "ALLOW",
    "reason": "VERIFIED",
    "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33",
    "actionId": "0b6b3b3a-5b8a-4f0e-9c52-0c1c4f2f7d11",
    "tier": 1,
    "serviceDid": "did:zid:1111...1111",
    "credentialLevel": "verified",
    "claims": {
        "verifiedAgentCert": {
            "agentName": "alpha-bot",
            "ownerVerified": "true",
            "evidenceProvider": "mydigitalid",
            "evidenceAssuranceLevel": "HIGH",
            "evidenceDate": "2026-11-01T09:00:00Z"
        }
    },
    "agentDid": "did:zid:4444...4444",
    "ownerDid": "did:zid:5555...5555",
    "idIssuer": "mydigitalid",
    "policyTerms": "[{\"tool\":\"GetBalance\",\"endpoint\":\"/v1/balance\",\"enable\":true,\"policy\":{\"tradeAmountMax\":500}}]",
    "serviceVersion": "1.2.0",
    "results": [
        { "type": "agentCert", "status": "VALID" },
        { "type": "policyVc", "status": "VALID" }
    ]
}
```

| Type | Params | Description |
| --- | --- | --- |
| string | `iss` | AVG's address. Compare it with the address you call. |
| string | `aud` | Who the verdict is for. Hosted AVG: your service id (`svc_...`). Local AVG: the service name in its config file. **You never send it**: you only compare it with the value you expect. No service id at hand? Compare `serviceDid` with your own did:zid, or keep the `aud` of your first verified verdict. |
| string | `jti` | The challenge id. Use each verdict once. |
| integer | `iat` / `exp` | When the verdict was made and when it stops being valid (seconds since 1970, UTC). Good for 5 minutes by default (the operator can set 30 seconds to 1 hour). Always read `exp`. Never accept it after `exp`. |
| string | `decision` | `ALLOW` or `DENY`. |
| string | `reason` | `VERIFIED` for an ALLOW, else the reason code. See [Result and Error Codes](result-and-error-codes.md). |
| string | `challengeId` | Equal to `jti`. Must be the challenge you created for this call. |
| string | `actionId` | The action of the challenge (Tier 1 to 4), else `null`. Must be the one of this call. |
| integer | `tier` | 0 to 4. Must be this call's tier. |
| string | `serviceDid` | The did:zid of the service, as in the challenge. |
| string | `credentialLevel` | ALLOW only. `basic` or `verified`: which Agent Cert was shown. |
| object | `claims` | ALLOW only. The shared claims, grouped by credential: `verifiedAgentCert`, `basicAgentCert`, `nationalIdVc` or `passportVc`. Values are strings. A proven age check (not available yet) would show as `ageOver<N>: true` in the Identity VC. |
| string | `agentDid` | ALLOW only. The agent's DID (the holder of the key that signed the proof). |
| string | `ownerDid` | ALLOW only. The owner's DID. Always there for a Verified cert; a Basic cert has none. |
| string | `idIssuer` | ALLOW only, Verified cert. The ID issuer (`evidenceProvider`), for example `mydigitalid`. |
| string | `policyTerms` | ALLOW only, Request 2 (Tier 1 to 4). The tier's terms exactly as the PolicyVC holds them: JSON text, a list of tools with `tool`, `endpoint`, `enable` and the owner's `policy` values. **AVG does not check the call against them: your service applies them.** |
| string | `serviceVersion` | ALLOW only, Request 2. The service version the owner's settings were built from. |
| array of string | `missingClaims` | DENY `MISSING_CLAIMS` only. What was not shown: claims, `ownerDid`, or `ageOver<N>` (age check not available yet). |
| array of object | `results` | One entry per credential the challenge lists, in order: `VALID`, `INVALID` (with the reason) or `NOT_CHECKED` (the check stopped before it). Never holds a claim value or a credential id. |

A DENY never carries claims, owner or agent details, or PolicyVC terms.

***

## **How to Check the Verdict**

| Step | Check | On failure |
| --- | --- | --- |
| 1 | Take the `kid` from the JWS header and find that key in the set at `GET /.well-known/jwks.json`. Fetch the set again if the `kid` is unknown. | Refuse the call (`VERDICT_INVALID`). |
| 2 | Check the ES256 signature. | Refuse the call (`VERDICT_INVALID`). |
| 3 | `iss` is AVG's address; `aud` is the value you expect (your service id on a hosted AVG, the Local AVG's service name). You only compare it; it is not sent to AVG. | Refuse the call. |
| 4 | `exp` has not passed. | Refuse the call. |
| 5 | `jti` and `challengeId` are the challenge you created for this call, used once. | Refuse the call (`VERDICT_INVALID`). |
| 6 | `actionId` and `tier` are this call's. | Refuse the call (`VERDICT_INVALID`). |
| 7 | Only then read `decision`. On ALLOW, apply `policyTerms` (Tier 1 to 4) to the call and give the agent a proof token. | Refuse with the `reason`. |

```javascript
const { createRemoteJWKSet, jwtVerify } = require("jose");

const AVG = "https://avg.zetrix.com";
const jwks = createRemoteJWKSet(new URL(`${AVG}/.well-known/jwks.json`));

async function checkVerdict(verdict, { expectedAud, challengeId, actionId, tier }) {
  const { payload } = await jwtVerify(verdict, jwks, {
    algorithms: ["ES256"],
    typ: "avg-verdict+jwt",
    issuer: AVG,
    audience: expectedAud,        // your service id (hosted) or service name (Local). Only compared: never sent to AVG
  });
  if (payload.jti !== challengeId || payload.challengeId !== challengeId) return null;
  if ((payload.actionId ?? null) !== (actionId ?? null) || payload.tier !== tier) return null;
  return payload;                 // exp was checked by jwtVerify; now read payload.decision
}
```

`expectedAud` is a value you keep in your own settings. If you do not have your service id yet, drop `audience` from the call and compare `payload.serviceDid` with your own did:zid, or log `payload.aud` of your first verified verdict and keep it.

***

## **Notes**

* **Single use.** A verdict, ALLOW or DENY, uses the challenge up. Of two calls racing for one challenge only one gets a verdict; the other gets `422 PROOF_REQUEST_ALREADY_USED`. Keep the verdict: it cannot be fetched again.
* **No verdict means no pass.** On `503 VERIFIER_UNAVAILABLE` or `500` the service fails closed. On `503` the challenge stays open, so send the same call again after `Retry-After`.
* **A verdict proves identity and the owner's settings only.** Deciding whether to serve the call is the service's decision.
* **Callback:** a hosted AVG sends none. A Local AVG can also post the same verdict to a URL you set; the answer of `POST /v1/verify` is still the verdict you act on.
* **Proof token:** after an ALLOW, the service gives the agent a proof token, and the agent calls the tool again with it in the `PROOF-RESPONSE` header (`{x401Version, challengeId, proofToken}`). The service checks its own token without calling AVG. See **x401 Headers** in [API Specification](README.md).
