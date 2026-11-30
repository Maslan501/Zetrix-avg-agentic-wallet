# Service Cert

When a registry controller approves a service, MBI issues it a Service Cert at the Zetrix Registry's request: a did:zid VC that names the registry controller as approver. Suspend or delist revokes it. This gives services a verifiable identity now, so a later phase can let agents check services before sharing data.

{% hint style="info" %}
Agents verifying a service's Service Cert is **not** in Phase 1.
{% endhint %}

## **Business Rules**

| Rule | Detail |
| --- | --- |
| Issuer | MBI issues the Service Cert. The Zetrix Registry asks MBI to issue, revoke and renew it, using the Zetrix issuer client. The Zetrix Registry Admin creates or updates the Registry entry and the Registry does the rest. SSIVC is not involved. |
| DID vs cert | The service keeps its did:zid when its cert is revoked and a new one is issued. |
| Content | Service did:zid (subject), service name, endpoint domain, service type, registry controller name (approver), approval date, `validUntil`. |
| Approver visibility | The approver name is shown in the portal to Zetrix users only. |
| Idempotent | A retried issue or revoke call never creates a second cert. |

## **Lifecycle**

| Event | Action |
| --- | --- |
| Approve | Issue a Service Cert. |
| Update (name or endpoint domain changed) | Issue a new cert; revoke the old one. |
| Suspend | After AVG blocks the service, the Registry entry is suspended and the Registry revokes the cert. API keys kept. Revoked status written to the Zetrix chain. |
| Reactivate | The Registry entry is reactivated first and the Registry issues a new cert with a new ID; AVG is set Active after that. The old cert stays revoked; revoked certs are never restored. |
| Delist | After AVG revokes the API keys, the Registry entry is removed and the Registry revokes the cert. |
| 30 days before expiry (Active) | The Zetrix Registry's daily job asks MBI for a new cert; the old one is revoked once the new one is issued. |

## **Validity**

`validUntil` = issue date + 12 months. A Service Cert is valid only when it is not past expiry, not revoked on the Zetrix chain, and issued by the Zetrix issuer through MBI.

## **Failure Handling**

| Failure | Behaviour |
| --- | --- |
| Issue fails | If MBI fails to issue (Registry entry and AVG already succeeded): service Active; cert status "issue failed" with Retry. |
| Revoke fails (MBI) | Service stays blocked in AVG (calls still rejected) and the listing is hidden; cert status "revoke failed" with Retry. |
| Registry unavailable during suspend or delist | Status "suspend incomplete" with Retry. AVG still blocks the service; the listing stays visible and the cert stays valid until the retry succeeds. |
| Renewal fails | Zetrix Registry Admin shows "renewal failed" with Retry. |

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-09-service-cert.svg" alt="Issue and revoke Service Cert"><figcaption><p>Issue and revoke Service Cert for approved services</p></figcaption></figure>
