# Discover Services

## **find\_services**

Searches the Zetrix registry for approved services by keyword and optional service type.

**Description**

Agents need a trusted place to find services. Only services approved through the Zetrix Registry Admin and currently Active appear. Each result shows the service's tools, the tier of each tool, and what each tier needs (Agent Cert, ID issuers, identity requirement and claims), so the agent can tell the owner early what proof a service will ask for. In Phase 1.5 agents search the Zetrix registry (the source of truth); searching OpenAgenet directly is not in Phase 1.5.

**Wallet Tool**

| Tool | Provided by |
| --- | --- |
| `find_services` | Zetrix Agentic Wallet MCP |

**Input:** *(JSON)*

```json
{
    "query": "insurance quote",
    "serviceType": "Tool or API",
    "limit": 10
}
```

| Type | Params | Required | Description |
| --- | --- | --- | --- |
| string | `query` | Yes | Free-text keyword. 2 to 100 characters, trimmed, no emojis. |
| string | `serviceType` | No | `Agent Service`, `Skill`, `MCP Server` or `Tool or API`. |
| integer | `limit` | No | 1 to 50. Default 10. |

**Validation Rules**

| Field | Rule | Error Message |
| --- | --- | --- |
| `query` | 2 to 100 characters | "query too short" |
| `limit` | 1 to 50 | "invalid limit" |

**Output:** *(JSON)*

Each result is a service card.

```json
{
    "services": [
        {
            "serviceName": "QuickQuote Insurance API",
            "did": "did:zid:7a1c...9f02",
            "didOan": "did:oan:<routing code>:<suffix>",
            "serviceType": "Tool or API",
            "description": "Instant motor insurance quotations.",
            "verifiedEndpoints": ["https://api.quickquote.com/v1"],
            "serviceVersion": "1.2.0",
            "policyTemplateId": "<PolicyVC templateDID>",
            "tools": [
                {
                    "tool": "GetQuote",
                    "endpoint": "/v1/quote",
                    "description": "Get a motor insurance quote.",
                    "tier": 0
                },
                {
                    "tool": "BuyPolicy",
                    "endpoint": "/v1/policy",
                    "description": "Buy the quoted policy.",
                    "tier": 3,
                    "ownerSettings": ["dailyTransactionAmount"]
                }
            ],
            "tiers": [
                {
                    "tier": 0,
                    "acceptedAgentCert": "Basic or Verified",
                    "claimCeiling": ["agentName"]
                },
                {
                    "tier": 3,
                    "acceptedAgentCert": "Verified",
                    "acceptedIdIssuers": ["mydigitalid", "onfido"],
                    "identityRequirement": {
                        "idTypes": ["NATIONAL_ID", "PASSPORT"],
                        "issuingCountries": ["Any"]
                    },
                    "claimCeiling": ["agentName", "ownerVerified", "evidenceProvider", "ownerIdType", "ownerName"]
                }
            ],
            "registryController": "Example Registry Controller",
            "serviceCertId": "<service-cert-vc-id>"
        }
    ]
}
```

| Type | Params | Description |
| --- | --- | --- |
| string | `serviceName` | Service name from the approved application. |
| string | `did` | Service did:zid (key of the Zetrix registry). |
| string | `didOan` | Service OpenAgenet ID (did:oan). |
| string | `serviceType` | Service category. |
| string | `description` | Service description. |
| array of string | `verifiedEndpoints` | Endpoint URLs the service is called on, all on its verified domain. |
| string | `serviceVersion` | Service card version. The owner's tool settings (PolicyVC) are built from it. |
| string | `policyTemplateId` | PolicyVC template ID (templateDID). The same for every service. |
| array of object | `tools` | Each tool: name, endpoint path, description for the owner, risk tier (0 to 4, or Recovery) and the owner settings it has (Tier 1 to 4 only). |
| array of object | `tiers` | For each tier the service uses: accepted Agent Cert, accepted ID issuers, identity requirement (accepted ID types and issuing countries) and claim ceiling, with the age check (not available yet) if set. |
| string | `registryController` | Organisation that onboarded and vouches for the service. |
| string | `serviceCertId` | ID of the service's current Service Cert. |

{% hint style="info" %}
The service card holds **no AVG URL**. Agents never call AVG: they call the service, and the service asks AVG. The signed Service Cert is checked when the agent answers a challenge. See [Respond to Proof Request](respond-to-proof-request.md).
{% endhint %}

**Error Responses**

| Code | Message | Description |
| --- | --- | --- |
| QUERY\_TOO\_SHORT | `query too short` | Query under 2 characters. |
| REGISTRY\_UNAVAILABLE | `registry unavailable` | Registry did not answer within 5 seconds. The agent tells the owner and does not guess endpoints. |

**Notes**

* No match returns an empty list with no error.
* Only Active listings are returned. Suspended and delisted services are never returned.
* Search does not need an Agent Cert in Phase 1.5.
* The tool reads the Zetrix Registry Public API. See **Registry Public API** in [Registry and Service Cert](../registry/README.md).
