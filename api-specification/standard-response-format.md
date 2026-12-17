# Standard Response Format

AVG answers with plain JSON. On success the body is the resource itself; on failure it is an `Error` object.

## Success

`POST /v1/challenge` returns the stored challenge (`201`). Pass it to the agent **byte for byte**: the agent signs a hash of it.

```json
{
    "challengeId": "7f3c2a10-5b8e-4d1a-9c46-0e2b7a1d9f33",
    "nonce": "Zm9vYmFyMTIzNDU2Nzg5MGFiY2RlZmdoaWprbG1ub3A",
    "createdAt": "2026-12-10T09:00:00.000Z",
    "expiresAt": "2026-12-10T09:05:00.000Z",
    "tier": 0,
    "actionId": null,
    "credentials": [
        {
            "type": "agentCert",
            "accepted": [
                { "level": "verified", "templateId": "did:zid:2222...2222", "issuerDid": "did:zid:3333...3333" },
                { "level": "basic", "templateId": "did:zid:5555...5555", "issuerDid": "did:zid:3333...3333" }
            ],
            "acceptedIdIssuers": ["mydigitalid", "onfido"]
        }
    ],
    "requestedClaims": ["agentName", "ownerVerified", "evidenceProvider", "evidenceAssuranceLevel", "evidenceDate"],
    "service": { "name": "Example Exchange", "did": "did:zid:1111...1111" },
    "amount": null,
    "destination": null,
    "ageCheck": null
}
```

The hash the agent signs is the SHA-256 (hex) of the RFC 8785 (JCS) canonical JSON of this whole object: keys sorted at every level, no spaces, `null` fields included. `serviceReference` and `stateId` are not part of it.

`POST /v1/verify` returns the verdict (`200`). See [Signed Verdict](signed-verification-result.md).

## Error

```json
{
    "code": "CLAIMS_NOT_ALLOWED",
    "message": "These claims are not allowed for this service",
    "details": {
        "claims": ["dob"]
    }
}
```

| Type | Params | Description |
| --- | --- | --- |
| string | `code` | The error code. See [Result and Error Codes](result-and-error-codes.md). |
| string | `message` | For people. It can change: act on the `code`. |
| object | `details` | Optional. For example `{ "claims": [...] }` for `CLAIMS_NOT_ALLOWED`, `{ "fields": [...] }` for `INVALID_REQUEST` (field names, never values), `{ "retryAfterSec": 30 }` for `RATE_LIMITED` and `VERIFIER_UNAVAILABLE`. |

## Framework Errors

Three answers come from the web framework and use its own shape instead of `Error`:

| Status | When |
| --- | --- |
| 413 | The body is larger than 5 MB. |
| 415 | The request has no `Content-Type: application/json`. |
| 404 | The path does not exist, for example `{"message":"Route POST:/x not found","error":"Not Found","statusCode":404}`. |

## Verdict vs Error

A refused **check** is not an HTTP error: when the agent answered the challenge but what it showed is not good enough, `POST /v1/verify` returns `200` with a signed verdict whose `decision` is `DENY`. HTTP errors are used only when no verdict can be given, for example an invalid API key, a proof not made for this challenge, or AVG unable to read the Zetrix chain.

{% hint style="info" %}
The deprecated legacy calls use a compatible envelope (`{ success, object }`, and `{ success: false, messages }` on failure). They are off by default.
{% endhint %}
