# Authentication

Only the service backend calls AVG. Two things protect the flow:

| What | Who holds it | Used for |
| --- | --- | --- |
| AVG API key | The service backend (hosted AVG) | Authenticates the service's calls to `POST /v1/challenge`, `POST /v1/verify` and `GET /v1/logs`. |
| Verdict signing key | AVG only. The public keys are published at `GET /.well-known/jwks.json`. | AVG signs every verdict (ES256). The service checks the verdict with the public key. |

There is **no shared signing secret** and no HMAC in this flow. The agent does not authenticate to AVG at all: it proves it holds its key by signing the challenge, and the service passes that proof to AVG.

***

## API Key Authentication

The service's calls to a hosted AVG carry the API key of an **Active** service as a bearer token.

**Request Headers**

| Header | Type | Description |
| --- | --- | --- |
| `Authorization` | String | `Bearer <API key>`. The word `Bearer` is not case sensitive. |
| `Content-Type` | String | Always `application/json` |

```
Authorization: Bearer YOUR_AVG_API_KEY
```

The API key is all AVG needs to know who you are. You never send a service id.

Keep the key on your backend only: never in an agent, a browser, a log or a repository.

**Calls that need the key**

| Call | API key |
| --- | --- |
| `POST /v1/challenge` | Required (hosted AVG) |
| `POST /v1/verify` | Required (hosted AVG) |
| `GET /v1/logs` | Required (hosted AVG only) |
| `GET /health` | Open |
| `GET /.well-known/jwks.json` | Open |

**Error Responses**

| Status | Code | Description |
| --- | --- | --- |
| 401 | INVALID\_API\_KEY | Key missing, unknown, revoked or expired, or the service was delisted (delisting revokes all its keys). Do not retry with the same key. |
| 403 | SERVICE\_SUSPENDED | The service is Suspended. |
| 429 | RATE\_LIMITED | Over the per-service or per-address limit. `Retry-After` header returned. A wrong key does not use up the service's allowance. |

{% hint style="info" %}
A **Local AVG** runs inside the service's own network and has **no API key**: no `401` and no `403`. It must not be reachable from the internet.
{% endhint %}

***

## Key Lifecycle

| Rule | Detail |
| --- | --- |
| Shown once | The key is shown once, when the service is approved or the key is rotated. AVG keeps only a hash. |
| Maximum keys | At most 2 keys work at the same time. |
| Rotate | Creates a new key and sets the old key to `Expiring`. The expiring key keeps working for 24 hours, then is revoked automatically. |
| Revoke | Stops the key at once. AVG rejects it within 60 seconds. Reason mandatory. |
| Last key | Revoking the only active key is allowed, but the service stops working until a new key is created. |
| Status values | `Active`, `Expiring`, `Revoked` |

Key rotation and revocation are done in the Zetrix Registry Admin by an Approver or Client Admin (own company) or a Zetrix Super Admin. Services on a Local AVG have no Zetrix API key.

***

## Verdict Keys

AVG signs every verdict with its own private key. The public keys are a JWK Set at `GET /.well-known/jwks.json` (open, no API key).

| Rule | Detail |
| --- | --- |
| Algorithm | ES256 (ECDSA P-256). One public key per entry. |
| Finding the key | The verdict header names its key by `kid` (the RFC 7638 thumbprint of the key). |
| Caching | Cache the set for the time in `Cache-Control` (5 minutes). Fetch it again when a verdict names a `kid` you do not have. |
| Rotation | After a key change the retired public key stays in the set for **24 hours**, so a verdict signed just before the change can still be checked. |
| Private key | Never leaves AVG. |
| Not enabled | `404 NOT_FOUND` while this AVG has no verdict signing key set. |

See [Signed Verdict](signed-verification-result.md) for how to check a verdict.

***

## Agent Proof of Key Possession

The agent signs a hash of the challenge with the key of its DID and sends the proof to the service, which passes it to AVG in `POST /v1/verify`. AVG checks this **first**:

* `proof` is a compact JWS (EdDSA) whose payload is `{"challenge": "<hash>", "holder": "<agent DID>"}`.
* `<hash>` is the SHA-256 (hex) of the RFC 8785 (JCS) canonical JSON of the challenge **exactly as** `POST /v1/challenge` returned it.
* AVG hashes its own stored copy and compares. A changed or different challenge gives `400 CHALLENGE_MISMATCH`; the challenge stays open.
* `holderPublicKey` must be the key of the presentation holder.

***

## Legacy Flow Only

The HMAC **signing secret** belongs only to the deprecated legacy AVG 1.1.0 flow (off by default). Services on the current flow do not need it.
