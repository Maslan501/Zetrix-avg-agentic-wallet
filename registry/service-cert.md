# Service Cert

When a registry controller approves a service and Zetrix Super Admin signs it off, MBI issues it a Service Cert (template 2.0.0) at the Zetrix Registry's request. It is a did:zid VC that names the registry controller as approver and pins what agents need to trust the service: its verified endpoints, each tier's settings and, for a Skill, the package hash. Suspend or delist revokes it.

Agents' wallets check the Service Cert before sharing anything. Without a valid Service Cert, agents cannot use the service: wallets return `SERVICE_CERT_INVALID`.

## **Business Rules**

| Rule | Detail |
| --- | --- |
| Issuer | MBI issues the Service Cert. The Zetrix Registry asks MBI to issue, revoke and renew it, using the Zetrix issuer client. The Zetrix Registry Admin creates or updates the Registry entry and the Registry does the rest. SSIVC is not involved. |
| DID vs cert | The did:zid is the service's identity. The Service Cert is a credential MBI issues to that did:zid. The service keeps its did:zid when its cert is revoked and a new one is issued. |
| Service DID and key | The Zetrix Registry creates the did:zid (and the linked did:oan) when the entry is created on approval, so the cert carries both from the first issue. The Zetrix Registry holds the private key; the service never receives it. |
| Approver | The cert names the registry controller (company name) as approver, so anyone checking the cert can see which company vouched for the service. The registry controller has no DID; Zetrix, as issuer, states the approval. The approver name is shown in the Zetrix Registry Admin to Zetrix users only. |
| No AVG URL | The cert holds no AVG URL. Agents never call AVG. |
| Cert vs service card | Endpoints and tier settings come from the cert. The tool list and each tool's tier come from the [service card](README.md#service-card), which also shows the current cert ID. |

## **Content**

| Field | Description |
| --- | --- |
| `credentialSubject.id` | The service's did:zid. |
| `validUntil` | Expiry date: issue date + 12 months. |
| `serviceDidOan` | The service's OpenAgenet ID (did:oan). Created with the entry, so the cert has it even when the OpenAgenet mirror is not used. |
| `serviceName` | Service name from the approved application. |
| `endpointDomain` | Domain of the service endpoint URL, e.g. `api.example.com`. |
| `serviceType` | Agent Service, Skill, MCP Server, or Tool or API. |
| `approverName` | The registry controller (company) that approved the service. |
| `approvalDate` | Date the service was approved. |
| `verifiedEndpoints` | Every endpoint URL the service is called on, all on the domain that passed the domain check. The wallet answers a challenge only on a verified endpoint. |
| `tierSettings` | For each tier the service uses: accepted Agent Cert, accepted ID issuers, identity requirement (ID types, issuing countries) and claim ceiling, with the age check (not available yet). Wallets read these from the cert. |
| `servicePublicKey` | The service's own public key. Optional in Phase 1.5; left out when the service gave none. |
| `skillPackage` | Skill only: version, download URL and SHA-256 hash of the package. Zetrix works out the hash at sign-off from the package at the download URL. Empty for other service types. |

## **Lifecycle**

| Event | Action |
| --- | --- |
| Approve and sign off | The Zetrix Registry creates the entry and the did:zid, then asks MBI to issue a Service Cert. Agents can use the service once its cert is issued, usually within seconds. |
| Update | A signed-off update that changes the service name, endpoints, public key, any tier setting in the cert or, for a Skill, the package gets a new cert. The old cert stays valid, and wallets use its settings, until the new one is issued. The old cert is then revoked. |
| Suspend | The Zetrix Registry Admin blocks the service in AVG first, then suspends the Registry entry. The Registry revokes the cert automatically and hides the listing. Wallets stop answering its challenges within 60 seconds. API keys are kept. Revoked status is written to the Zetrix chain. |
| Delist | As suspend, but the Registry entry is removed and the API keys are also revoked. The cert cannot be restored. |
| Reactivate | The Registry entry is reactivated first. The Registry refuses, and asks to try again later, if the old cert is not revoked yet or an issue or revoke failed and was not retried; AVG then stays Suspended. Otherwise the Registry accepts and issues a new cert with a new ID in the background, and AVG is set Active at once. Revoked certs are never restored. |
| Renewal (30 days before expiry, Active only) | The Zetrix Registry's daily job checks the DNS TXT record (`_zetrix-verify.<endpoint domain>`) again. If it is found, the Registry asks MBI for a new cert, and the old one is revoked once the new one is issued. If it is missing, renewal stops. |

## **Validity**

`validUntil` = issue date + 12 months. A Service Cert is valid only when all are true:

* it is not past `validUntil`
* it is not revoked on the Zetrix chain
* it was issued by the Zetrix issuer through MBI

{% hint style="info" %}
If renewal stops or fails, agents can keep using the service until the old cert expires. After that, wallets refuse it. The Zetrix Registry Admin shows the problem from 30 days before expiry.
{% endhint %}

## **Failure Handling**

| Failure | Behaviour |
| --- | --- |
| Issue fails | If MBI fails to issue (Registry entry and AVG already succeeded): the service is Active in AVG, but agents cannot use it until the cert is issued. Cert status "issue failed" with Retry. For an update, the old cert stays valid and agents keep the old settings until Retry works. |
| Revoke fails (MBI) | The service stays blocked in AVG (calls still rejected) and the listing is hidden. Cert status "revoke failed" with Retry. |
| Registry unavailable during suspend or delist | AVG still blocks the service. Status "suspend incomplete" with Retry. The listing stays visible and the cert stays valid until the retry works. |
| DNS record missing at renewal | Renewal stops; the Zetrix Registry Admin shows "domain check failed". The old cert stays valid until it expires. |
| Renewal fails | The Zetrix Registry Admin shows "renewal failed" with Retry. The old cert stays valid until it expires. |

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-09-service-cert.svg" alt="Issue and revoke Service Cert"><figcaption><p>Issue and revoke Service Cert for approved services</p></figcaption></figure>
