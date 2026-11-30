# Zetrix Registry Listing

Zetrix runs its own independent registry. It is the source of truth for which services are approved and active. Agents search the Zetrix registry in Phase 1.

{% hint style="info" %}
OpenAgenet mirroring is not in place yet; it is to be confirmed with CAICT. Until then, services are listed in the Zetrix registry only.
{% endhint %}

## **Business Rules**

| Rule | Detail |
| --- | --- |
| Source of truth | The Zetrix registry decides what is listed. |
| Entry first | On approval the Zetrix Registry Admin creates the Registry entry. The Registry creates the service did:zid and lists the service at once. |
| Service DID keys | Zetrix signs the service's listing, and every update, with the did:zid key held by the Zetrix Registry. The service cannot change its listing directly; changes go through the Zetrix Registry Admin. |
| Async with retry | The Zetrix listing is created with the entry. Updates to the Zetrix listing run in the background. Retry after 1, 5 and 15 minutes, then status `SYNC_FAILED` shown in the portal with manual Retry (Super Admin). No email alert. |
| Order safety | For suspend and delist, AVG first, then the Registry entry (the Registry revokes the Service Cert and updates the listing). For approval and reactivate, the Registry entry first, then AVG. |
| Target time | The Zetrix registry is updated within 60 seconds. |

## **Triggers**

| Zetrix Registry Admin event | Zetrix registry |
| --- | --- |
| Approve | Create entry and listing (listed at once) |
| Edit of public details | Update |
| Suspend | Hide |
| Reactivate | Show |
| Delist | Remove |

## **Listing Content**

| Field | Description |
| --- | --- |
| Service did:zid | Identifier. |
| Service name, type, endpoint, description | From the approved application. |
| Required credential and requested claims | What the service asks agents for. |
| Registry controller | Who vouches for the service. |
| Service Cert ID | Current Service Cert. |
| AVG URL | Where agents submit VPs for this service. Set by Zetrix; Phase 1: the Zetrix AVG URL. |

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-08-registry-sync.svg" alt="Publish listing in the Zetrix Registry"><figcaption><p>Publish listing in the Zetrix Registry</p></figcaption></figure>
