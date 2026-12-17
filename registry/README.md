# Registry and Service Cert

To onboard a service into the Zetrix Registry, it needs to pass through the **Zetrix Registry Admin**, where a registry controller appointed by Zetrix reviews and approves it. Every new service and every update then needs the Zetrix Super Admin sign-off. Every approved service gets an identifier, a credential and a service card:

| Item | What it is | Analogy |
| --- | --- | --- |
| Service **did:zid** | The service's identity on Zetrix. Key of the Zetrix Registry and subject of the Service Cert. Created by the Zetrix Registry when the entry is created on approval. The service keeps it when its cert is revoked and a new one is issued. | ID number |
| **Service Cert** (template 2.0.0) | A VC issued by MBI at the Zetrix Registry's request, to the did:zid. It names the registry controller that approved the service and pins the verified endpoints, each tier's settings, the service public key (if given) and, for a Skill, the package hash. Agents' wallets check it before sharing anything. | Licence |
| **Service card** | The service's public entry in the Zetrix Registry. It tells agents, before they call, what each tool does and what it needs. | Price list |

Zetrix, through the Zetrix Registry, controls the service DID and holds its keys; they never leave Zetrix. The registry controller itself has no DID.

## **Service Card**

| Field | Description |
| --- | --- |
| Tools | Each tool the service offers, with its endpoint path (e.g. `/v1/withdraw`), a description for the owner and its risk tier (Tier 0 to 4, or Recovery). See the [Tier Mapping Guide](../getting-started/tier-mapping-guide.md). A tool that is not listed is denied by the service. |
| Owner settings | Per Tier 1 to 4 tool: the limits or choices the owner can set for the agent, e.g. a daily amount or the pairs it can trade. Each has a key, a setting description and a type, stored as JSON Schema. Amounts are only on Tier 3 and 4 tools, with one currency per tool. Tier 0 and Recovery tools have none. |
| Service version | The current version. Every update needs a higher version. |
| PolicyVC templateDID | One template for every service. The agent's wallet names it when it asks MBI for the owner's PolicyVC for this service. |
| Tier settings | For each tier in use: the accepted Agent Cert, accepted ID issuers, identity requirement (accepted ID types and issuing countries) and claim ceiling, with the age check (not available yet) if used. |
| Verified endpoints | Every endpoint the service is called on, all on the domain that passed the domain check. Wallets answer challenges only on these. |
| Service Cert | The current Service Cert ID and the signed VC, so wallets can check it. |

The service card has no AVG URL. Agents never call AVG; the service backend calls it.

**Owner setting types**

| Type | Stored on the service card | Owner value in the PolicyVC |
| --- | --- | --- |
| Number | `{"type":"number"}`. An amount adds `"x-unit":"currency"` and `"x-currency"`, e.g. `"MYR"`. | `500` |
| Yes or No | `{"type":"boolean"}` | `true` |
| Pick one | `{"type":"string","enum":["BUY","SELL"]}` | `"BUY"` |
| Pick many | `{"type":"array","items":{"type":"string","enum":["BTCMYR","ETHMYR"]},"uniqueItems":true}` | `["BTCMYR","ETHMYR"]` |
| Text | `{"type":"string"}` | `"any text"` |
| Text list | `{"type":"array","items":{"type":"string","format":"email"},"maxItems":5}`. No format means any text; Phone uses `"format":"phone"`. | `["a@example.com"]` |
| Date | `{"type":"string","format":"date"}` | `"2026-12-31"` |

Every setting also carries a `description` and is listed under its tool by its key. A setting has no minimum or maximum: for both, the service lists two Number settings, e.g. `tradeAmountMin` and `tradeAmountMax`.

{% hint style="info" %}
The exact field names on the service card are set by the Zetrix Registry. The table shows the agreed shape.
{% endhint %}

| Page | Description |
| --- | --- |
| [Zetrix Registry Listing](zetrix-registry-and-openagenet.md) | How listings are created, updated, hidden, shown and removed. |
| [Service Cert](service-cert.md) | How Service Certs are issued, renewed and revoked. |
| [Tier Mapping Guide](../getting-started/tier-mapping-guide.md) | How to pick a risk tier for each tool. |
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
A card may have no `didOan`; a missing `didOan` is not an error. In UAT, `agentRegistry` uses the testnet chain.
{% endhint %}
