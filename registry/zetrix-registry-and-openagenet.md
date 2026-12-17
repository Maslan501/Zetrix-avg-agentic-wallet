# Zetrix Registry Listing

Zetrix runs its own independent registry. It is the source of truth for which services are approved and active. Agents search the Zetrix Registry in Phase 1.5, and only find services that are currently approved and active.

## **Business Rules**

| Rule | Detail |
| --- | --- |
| Source of truth | The Zetrix Registry decides what is listed. |
| Entry first | On Zetrix Super Admin sign-off the Zetrix Registry Admin creates the Registry entry. The Registry creates the service did:zid and lists the service at once, with its tools and tiers. |
| Service DID keys | Zetrix holds the private keys of the service DIDs; they never leave Zetrix. The service cannot change its listing directly; changes go through the Zetrix Registry Admin, with Zetrix Super Admin sign-off. |
| OpenAgenet mirror | Optional. If the application has the OpenAgenet fields, the listing is also registered on OpenAgenet. A mirror failure never blocks or changes the Zetrix listing. |
| Async with retry | The Zetrix listing is created with the entry. Updates to the Zetrix listing run in the background. Retry after 1, 5 and 15 minutes, then status failed, shown in the Zetrix Registry Admin with manual Retry. No email alert. |
| Order safety | Suspend and delist: AVG is updated first, then the Registry entry (the Registry revokes the Service Cert and hides or removes the listing). Approval and reactivate: the Registry entry first, then AVG. |
| Target time | The Zetrix Registry is updated within 60 seconds. |

## **Triggers**

| Zetrix Registry Admin event | Zetrix Registry |
| --- | --- |
| Approve (after Zetrix Super Admin sign-off) | Create entry and listing (listed at once) |
| Signed-off update | Update the listing |
| Suspend | Hide |
| Reactivate | Show |
| Delist | Remove |

## **Listing Content**

The listing is the service's [service card](README.md#service-card).

| Field | Description |
| --- | --- |
| Service did:zid | Identifier. |
| Service name, type, endpoint, description | From the approved application. |
| Service version | Current version. |
| Tools | Each tool with its endpoint path, description, risk tier and owner settings. |
| Tier settings | For each tier: accepted Agent Cert, accepted ID issuers, identity requirement and claim ceiling. |
| Verified endpoints | Every endpoint the service is called on. |
| PolicyVC templateDID | The template the wallet names when it asks for the owner's PolicyVC. |
| Registry controller | Who vouches for the service. |
| Service Cert | The current cert ID and the signed VC, so wallets can check it. |

There is no AVG URL in the listing. Agents never call AVG.

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-08-registry-sync.svg" alt="Publish listing in the Zetrix Registry"><figcaption><p>Publish listing in the Zetrix Registry</p></figcaption></figure>
