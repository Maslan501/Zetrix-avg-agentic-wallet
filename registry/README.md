# Registry and Service Cert

To onboard a service into the Zetrix Registry, it needs to pass through the **Zetrix Registry Admin**, where a registry controller appointed by Zetrix reviews and approves it. Every approved service then gets an identifier and a credential:

| Item | What it is | Analogy |
| --- | --- | --- |
| Service **did:zid** | The service's identity on Zetrix. Key of the Zetrix registry and subject of the Service Cert. Created by the Zetrix Registry when the entry is created on approval. | ID number |
| **Service Cert** | A VC issued by MBI at the Zetrix Registry's request, to the did:zid, naming the registry controller that approved the service. | Licence |

Zetrix, through the Zetrix Registry, controls the service DID and holds its keys; they never leave Zetrix. The registry controller itself has no DID.

{% hint style="info" %}
OpenAgenet mirroring (and a service did:oan) is not in place yet; it is to be confirmed with CAICT.
{% endhint %}

| Page | Description |
| --- | --- |
| [Zetrix Registry Listing](zetrix-registry-and-openagenet.md) | How listings are created, hidden, shown and removed. |
| [Service Cert](service-cert.md) | How Service Certs are issued, renewed and revoked. |
| **Agent Endpoints** (Registry Public API) | API reference for searching the registry and reading agent cards, generated from the Zetrix Registry OpenAPI specification. |

***

## **Registry Public API**

Agents find services through the Zetrix Registry Public API. It is open: no API key and no login. The full reference, with schemas, code samples and **Test it**, is generated from the Zetrix Registry OpenAPI specification and listed under this section as **Agent Endpoints**, with **Models** and **Download OpenAPI spec**.

| Environment | Base URL |
| --- | --- |
| Production | `https://agent-registry.zetrix.com` |
| UAT (development and testing) | `https://agent-registry.myegdev2.com` |

| Method | URL | Description |
| --- | --- | --- |
| GET | `/v1/entries` | List and search `Listed` entries. Filter with `type`, search with `q` (2 to 100 characters), page with `limit` (1 to 50, default 10) and `offset`. |
| GET | `/v1/entries/{id}/agent-card.json` | The entry's agent card: the ERC-8004 registration file plus a `zetrix` block. Send `If-None-Match` to get `304` while the card is unchanged. |
| GET | `/health` | Liveness and database reachability. |

**How an agent uses it**

1. Search the list (`GET /v1/entries`) and pick a service.
2. Read that service's agent card from its `agentCardUrl`.
3. Check the card: `active` is `true`, `supportedTrust` contains `Service Cert`, and `zetrix.requiredCredential` / `zetrix.allowedClaims` show which Agent Cert and claims the service may ask for.
4. Call the service endpoint in `services[0]` directly. The service answers with its own x401 / AVG flow; the registry is not part of that call.
5. Re-read the card later with `If-None-Match`.

| Entry state | List | Agent card |
| --- | --- | --- |
| Listed | Shown | `200`, `active: true` |
| Suspended | Not shown | `200`, `active: false`. Do not call the service. |
| Removed, pending or unknown | Not shown | `404` |

**Limits:** 120 requests a minute per client address over all calls together. Over it: `429` with `Retry-After` (seconds).

{% hint style="info" %}
OpenAgenet mirroring is not in place yet, so cards have no `didOan`; a missing `didOan` is not an error. In UAT, `agentRegistry` uses the testnet chain.
{% endhint %}
