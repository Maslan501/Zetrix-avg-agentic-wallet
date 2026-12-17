# AVG VC Templates

The VC templates in the Zetrix Issuer Platform used in Phase 1.5. Template IDs are kept in backend configuration. The claims a service can pick at onboarding must match the keys below.

* **Mandatory:** set on the template.
* **Visibility:** Show for every field. It only changes the certificate card, not what is shared.
* **What is shared:** set in the wallet, not on the template. Personal claims are shared only when the service is approved to ask for them and the owner agrees.
* **Identity VCs:** one template per ID type. SSIVC checks the required fields before issue.
* **Validity and revoke status** are not template attributes. Template Expiry is `No` for all templates. Each VC gets its own expiry (`validUntil`) at issue. Revoke status lives on the Zetrix chain.

## **Template Settings**

| Template | Version | Repeat Issue | Renewal by Owner | VC Unique |
| --- | --- | --- | --- | --- |
| Basic Agent Cert | 2.0.0 | Yes | No | No |
| Verified Agent Cert | 2.0.0 | Yes | No | Yes |
| National ID VC | 1.0.0 | Yes | No | Yes |
| Passport VC | 1.0.0 | Yes | No | Yes |
| Service Cert | 2.0.0 | Yes | No | No |
| PolicyVC | 1.0.0 | Yes | No | No |

Driving Licence VC and Phone VC are reserved for a later phase. They are not issued in Phase 1.5.

{% hint style="info" %}
Verified Agent Cert 1.1.0 (the earlier cert with owner details on it) is revoked before Phase 1.5 goes live. AVG accepts only Verified Agent Cert 2.0.0. Owners apply again to get a Verified Agent Cert 2.0.0 and an Identity VC. Basic Agent Certs are not affected.
{% endhint %}

## **Who Handles Each VC**

MBI is the only issuer. Zetrix can also revoke any VC by hand in the Issuer Platform.

| VC or cert | Asks MBI to issue | Values come from | Asks MBI to revoke |
| --- | --- | --- | --- |
| Basic Agent Cert | Zetrix Agentic Wallet MCP | Zetrix Agentic Wallet MCP | Zetrix Agentic Wallet MCP (agent's signed request) |
| Verified Agent Cert | SSIVC, together with its Identity VC (both or none) | Wallet MCP: `agentName`, `ownerDid`, `ownerType`, consent. ZVG owner check facts, mapped by SSIVC. | SSIVC, together with its Identity VC (revoke from chat, replace) |
| National ID VC | SSIVC, together with its Agent Cert | ZVG owner check facts, mapped by SSIVC. `ownerDid` from the wallet MCP. | SSIVC, together with its Agent Cert |
| Passport VC | SSIVC, together with its Agent Cert | ZVG owner check facts, mapped by SSIVC. `ownerDid` from the wallet MCP. | SSIVC, together with its Agent Cert |
| Service Cert | Zetrix Registry | Zetrix Registry Admin (approved application) and Zetrix Registry | Zetrix Registry |
| PolicyVC | Zetrix Agentic Wallet MCP (zero fee) | Zetrix Agentic Wallet MCP (owner's choices and the service card) | Zetrix Agentic Wallet MCP |

## **One Pair per ID Type**

A Verified Agent Cert and the Identity VC issued with it from the same owner check are a **pair**. The Verified Agent Cert, National ID VC and Passport VC templates are all VC Unique `Yes` and Renewal `No`.

| Rule | Detail |
| --- | --- |
| VC Unique | MBI compares the `id` value. SSIVC sets it to `agentName` + `ownerIdType` after the ZVG result, for example `alpha-bot:PASSPORT`. The Agent Cert and its Identity VC have the same `id`. |
| Two ID types | Another `ownerIdType` gives another `id`. So an agent can hold one National ID pair and one Passport pair, at most two pairs. |
| Same ID type | The same `ownerIdType` gives the same `id`, from any ID issuer. The old pair must be revoked before a new one is issued, even if it has expired. |
| Replace with the same ID type | SSIVC revokes the chosen pair first, then issues the new pair. |
| Replace with another ID type | SSIVC issues the new pair first, then revokes the chosen pair. |
| Who checks | Only MBI checks for an existing pair (VC Unique). SSIVC does not. |
| No renewal | The owner applies again with a fresh owner check instead of renewing. |

**PolicyVC:** VC Unique `No`. One per agent per service. When the owner changes settings, the wallet revokes the old PolicyVC first, then asks MBI for the new one (zero fee). When only the end date changes, the new one is issued first, then the old one is revoked.

The **Set by** column below says where each value comes from and who sends it to MBI. "ZVG check fact, mapped by SSIVC" means ZVG reports the fact in its webhook and SSIVC maps it to the field. SSIVC ignores any of these values the agent sends.

***

## Basic Agent Cert

Template 2.0.0. Tier 0 only.

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The agent's own DID (did:zid) that the cert is issued to. Not a person's ID. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | Date the cert expires. Issue date + 12 months. | Set at issue. | Zetrix Agentic Wallet MCP |
| `agentName` (Agent Name) | The agent's unique name, chosen by the owner when applying. MBI checks the name is free at issue. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | Zetrix Agentic Wallet MCP |

***

## Verified Agent Cert

Template 2.0.0. Holds **no personal data**. The owner's details are on the Identity VC issued with it.

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The agent's own DID (did:zid) that the cert is issued to. Not a person's ID. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | Date the cert expires. Issue date + 12 months. | Set by MBI at issue (default 12 months). | MBI |
| `id` *(set by SSIVC at issue)* | The value the VC Unique check compares: `agentName` + `ownerIdType`, for example `alpha-bot:PASSPORT`. So the agent can hold one Agent Cert per ID type. | Mandatory: Yes (fixed) · Not offered as a claim | Wallet MCP sends `agentName`, SSIVC adds the `ownerIdType` |
| `agentName` (Agent Name) | The agent's unique name, chosen by the owner. MBI checks the name is free at issue. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | Wallet MCP, passed on by SSIVC |
| `ownerVerified` (Owner Verified) | `true`: the owner passed an identity check when this cert was issued. Live proof comes from a valid Identity VC. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | ZVG check fact, mapped by SSIVC |
| `ownerDid` (Owner DID) | Random DID made by the wallet MCP, one per agent. The same value is on every Agent Cert, Identity VC and PolicyVC of the agent. It cannot be traced to a person. | Mandatory: Yes · Visibility: Show · In AVG's verdict. Not offered as a claim. | Wallet MCP, passed on by SSIVC |
| `ownerType` (Owner Type) | `Individual` or `Organisation`. Always `Individual` in Phase 1.5. | Mandatory: No · Visibility: Show · Not offered as a claim | Wallet MCP, passed on by SSIVC |
| `ownerConsent` (Owner Consent) | `true` when the owner agreed to the issue. Always `true`. | Mandatory: No · Visibility: Show · Not offered as a claim | Wallet MCP, in the signed request (owner confirms in chat), passed on by SSIVC |
| `evidenceProvider` | The ID issuer of the owner check: `mydigitalid` or `onfido`. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | ZVG check fact, mapped by SSIVC |
| `evidenceMethod` | How the check was done. MyDigital ID: `eKYC-SSO`. Onfido: document check and face liveness (suggested value `eKYC-DOC-LIVENESS`). | Mandatory: No · Visibility: Show · Not a claim | ZVG check fact, mapped by SSIVC |
| `evidenceAssuranceLevel` | Strength of the owner check, set by Zetrix per ID issuer. MyDigital ID = `HIGH`. Onfido = `HIGH`. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | SSIVC (its own table per ID issuer) |
| `evidenceDate` | Date and time the owner passed the check. | Mandatory: Yes · Visibility: Show · **Default claim** (always shared) | ZVG check fact, mapped by SSIVC |

***

## National ID VC

Template 1.0.0. An Identity VC, issued with its Verified Agent Cert.

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The agent DID, same as on the Agent Cert. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | The document expiry date, if the ID issuer returns one. MyKad has none, so MBI sets the default 12 months. | Sent by SSIVC when ZVG returns an expiry date. Else the MBI default. | SSIVC (document expiry from ZVG), else MBI |
| `id` *(set by SSIVC at issue)* | The value the VC Unique check compares, for example `alpha-bot:NATIONAL_ID`. The same as its paired Verified Agent Cert. | Mandatory: Yes (fixed) · Visibility: Show · Not offered as a claim | Wallet MCP sends `agentName`, SSIVC adds `ownerIdType` |
| `ownerDid` | Same value as on the Agent Cert. | Mandatory: Yes · Visibility: Show · In AVG's verdict. Not a claim. | Wallet MCP, passed on by SSIVC |
| `ownerIdType` | `NATIONAL_ID` (fixed for this template). | Mandatory: Yes · Visibility: Show · **Default claim** | ZVG check fact, mapped by SSIVC |
| `issuingCountry` | Country that issued the document, ISO 3166-1 alpha-3, for example `MYS`. Through Onfido, a National ID must be from Malaysia (`MYS`). | Mandatory: Yes · Visibility: Show · Identity claim, **personal**. Needs justification and owner consent. | ZVG check fact, mapped by SSIVC |
| `documentNumber` | ID number, for example the MyKad number. | Mandatory: Yes · Visibility: Show · Identity claim, **personal**. Not shared by default. Shared with `ownerIdType` and `issuingCountry`. | ZVG check fact, mapped by SSIVC |
| `ownerName` | Legal name from the document. | Mandatory: Yes · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `dob` | Date of birth. | Mandatory: Yes · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `documentExpiryDate` | Document expiry date, if it has one (MyKad has none). | Mandatory: No · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `ownerConsent` | `true`: the owner agreed to share the document details for this VC. Set once the ZVG result is Success. | Mandatory: Yes · Visibility: Show · Not a claim | SSIVC |

***

## Passport VC

Template 1.0.0. An Identity VC, issued with its Verified Agent Cert. Passports are checked through Onfido.

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The agent DID, same as on the Agent Cert. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | The passport expiry date from Onfido. If empty, MBI sets the default 12 months. | Sent by SSIVC when ZVG returns an expiry date. Else the MBI default. | SSIVC (document expiry from ZVG), else MBI |
| `id` *(set by SSIVC at issue)* | The value the VC Unique check compares, for example `alpha-bot:PASSPORT`. The same as its paired Verified Agent Cert. | Mandatory: Yes (fixed) · Visibility: Show · Not offered as a claim | Wallet MCP sends `agentName`, SSIVC adds `ownerIdType` |
| `ownerDid` | Same value as on the Agent Cert. | Mandatory: Yes · Visibility: Show · In AVG's verdict. Not a claim. | Wallet MCP, passed on by SSIVC |
| `ownerIdType` | `PASSPORT` (fixed for this template). | Mandatory: Yes · Visibility: Show · **Default claim** | ZVG check fact, mapped by SSIVC |
| `issuingCountry` | Country that issued the passport, ISO 3166-1 alpha-3, for example `MYS`. | Mandatory: Yes · Visibility: Show · Identity claim, **personal**. Needs justification and owner consent. | ZVG check fact, mapped by SSIVC |
| `documentNumber` | Passport number. | Mandatory: Yes · Visibility: Show · Identity claim, **personal**. Not shared by default. Shared with `ownerIdType` and `issuingCountry`. | ZVG check fact, mapped by SSIVC |
| `ownerName` | Legal name from the document. | Mandatory: Yes · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `dob` | Date of birth. | Mandatory: Yes · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `documentExpiryDate` | Passport expiry date. | Mandatory: Yes · Visibility: Show · Identity claim, **personal** | ZVG check fact, mapped by SSIVC |
| `ownerConsent` | `true`: the owner agreed to share the document details for this VC. Set once the ZVG result is Success. | Mandatory: Yes · Visibility: Show · Not a claim | SSIVC |

Not copied from the passport: photo, MRZ, gender, address, place of birth and issue date.

***

## Service Cert

Template 2.0.0. Holds no AVG URL.

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The service's did:zid, created by the Zetrix Registry on approval. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | Issue date + 12 months. Renewed 30 days before expiry while the service is Active. | Set by the Zetrix Registry at issue. | Zetrix Registry |
| `serviceDidOan` (Service DID OAN) | The service's OpenAgenet ID (did:oan). The Zetrix Registry creates it with the entry, before the OpenAgenet call, so the cert has it even when the mirror is off. | Mandatory: Yes · Visibility: Show | Zetrix Registry |
| `serviceName` (Service Name) | Service name from the approved application. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `endpointDomain` (Endpoint Domain) | Domain of the service endpoint URL, for example `api.quickquote.com`. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `serviceType` (Service Type) | Category picked on the application. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `approverName` (Approver Name) | The registry controller (company) that approved the service. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `approvalDate` (Approval Date) | Date the service was approved. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `verifiedEndpoints` (Verified Endpoints) | Every endpoint URL the service is called on, all on the domain that passed the domain check. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |
| `skillPackage` | Skill only: version, download URL and SHA-256 hash of the package. Zetrix works out the hash from the package it gets at sign-off. Empty for other service types. | Mandatory: No · Visibility: Show | Zetrix Registry Admin (version and URL); hash by Zetrix at sign-off |
| `servicePublicKey` (Service Public Key) | The service's own public key. Optional in Phase 1.5. Left out when the service gave none. | Mandatory: No · Visibility: Show | Zetrix Registry Admin |
| `tierSettings` (Tier Settings) | For each tier the service uses: accepted Agent Cert, accepted ID issuers, identity requirement (ID types, issuing countries) and claim ceiling, with the age check (not available yet). Wallets read these from the cert. The tool list is on the service card, not in the cert. | Mandatory: Yes · Visibility: Show | Zetrix Registry Admin |

***

## PolicyVC

Template 1.0.0. Issued by MBI when the Zetrix Agentic Wallet MCP asks. Verified agents only, one per agent per service. One template for every service; what differs per service is inside `tier0` to `tier4`. No personal data and no spend totals. Daily limits are owner settings the service counts. See [Owner Tool Permissions](agent-wallet/owner-tool-permissions.md).

| Key (attribute name) | Description | Template rules | Set by |
| --- | --- | --- | --- |
| `credentialSubject.id` *(VC field)* | The agent's own DID (did:zid), same as on its Agent Cert. | Set by MBI at issue. | MBI |
| `validUntil` *(VC field)* | Never later than the latest `validUntil` of the agent's valid Verified Agent Certs. Re-issued with a new date when a new Verified Agent Cert is issued, or when a cert is revoked and the latest remaining one ends earlier. | Set at issue, on the wallet MCP's request. | Zetrix Agentic Wallet MCP |
| `ownerDid` (Owner DID) | Same value as on the agent's Verified Agent Cert and Identity VCs. AVG checks it matches. | Mandatory: Yes · Visibility: Show · In AVG's verdict. Not a claim. | Zetrix Agentic Wallet MCP |
| `serviceDid` (Service DID) | The service's did:zid. The PolicyVC is valid only for this service. | Mandatory: Yes · Visibility: Show · Checked by AVG | Zetrix Agentic Wallet MCP |
| `templateId` (Template ID) | The PolicyVC template ID (templateDID). The same for every service, and shown on every service card. The wallet names it when it applies to MBI. | Mandatory: Yes · Visibility: Show | MBI (the templateDID the wallet sends, from the service card) |
| `serviceVersion` (Service Version) | The service card version the owner's settings were built from. If the card shows a higher version with changed tools or owner settings, the wallet asks the owner to look at the changes and confirm their settings again. | Mandatory: Yes · Visibility: Show · Passed to the service in the signed verdict | Zetrix Agentic Wallet MCP (from the service card) |
| `tier0` (Tier 0 Tools) | JSON text, because VC attributes do not support lists or objects. The service's Tier 0 tools, each with `tool`, `endpoint` and `enable` (`true` or `false`). No owner settings. Kept so the owner's choice is recorded; Tier 0 calls carry no PolicyVC. | Mandatory: No · Visibility: Show | Zetrix Agentic Wallet MCP (owner's choices) |
| `tier1`, `tier2`, `tier3`, `tier4` (Tier 1 to 4 Tools) | JSON text, one attribute per tier. The tier's tools, each with `tool`, `endpoint`, `enable` and `policy` (the owner's value for each owner setting, by key). A tool missing from its current tier counts as not enabled. Every owner setting of an enabled tool has a value. | Mandatory: No · Visibility: Show · The VP shows only the tier the service asks for. Passed to the service in the signed verdict. | Zetrix Agentic Wallet MCP (owner's choices) |

Example `tier3` value:

```json
[{"tool":"PlaceOrder","endpoint":"/v1/order","enable":true,"policy":{"tradeAmountMin":10,"tradeAmountMax":500,"dailyTransactionAmount":2000,"pair":["BTCMYR","ETHMYR"]}}]
```

***

## Claim Key Reference

What a service can ask for in a challenge, and what the wallet shares.

* **Default claims** are always shared, without asking the owner. They hold no personal data.
* **Identity claims** are personal. They are offered only on Tier 1 to 4, only from the fields of the Identity VC templates the tier accepts. The service must be approved to ask for them, and the owner must agree in chat.
* **`ownerDid`** is not a claim. AVG returns it in the verdict so the service can recognise the same owner across calls.

| Claim key | Held on | Type |
| --- | --- | --- |
| `agentName` | Basic Agent Cert, Verified Agent Cert | Default |
| `ownerVerified` | Verified Agent Cert | Default |
| `evidenceProvider` | Verified Agent Cert | Default |
| `evidenceAssuranceLevel` | Verified Agent Cert | Default |
| `evidenceDate` | Verified Agent Cert | Default |
| `ownerIdType` | National ID VC, Passport VC | Default (once the tier accepts an ID type) |
| `issuingCountry` | National ID VC, Passport VC | Identity, personal. Added to the tier's claims when it accepts only some issuing countries. |
| `ownerName` | National ID VC, Passport VC | Identity, personal |
| `documentNumber` | National ID VC, Passport VC | Identity, personal. Shared with `ownerIdType` and `issuingCountry`. |
| `dob` | National ID VC, Passport VC | Identity, personal |
| `documentExpiryDate` | National ID VC, Passport VC | Identity, personal |
| `ageOver<N>` (age check (not available yet)) | National ID VC, Passport VC (proof on `dob`) | Identity. Proves the owner is at least N years old without showing `dob`. A tier asks for `dob` or the age check (not available yet), not both. |
| `ownerDid` | Verified Agent Cert, Identity VCs, PolicyVC | Not a claim. In AVG's verdict. |

***

## Other Credentials AVG Checks

From Tier 1, a challenge can also need these credentials. AVG accepts each only from the issuer of its configured template.

| Credential | When needed | What AVG checks |
| --- | --- | --- |
| Identity VC (National ID VC or Passport VC) | Tiers that set accepted ID types, identity claims or an age check (not available yet) | Issued with a Verified Agent Cert in the same VP: same `id` (for example `alpha-bot:PASSPORT`), same agent DID and `ownerDid`. ID type and issuing country within what the tier accepts. Trusted issuer, in date, not revoked. If none matches: `NO_VALID_IDENTITY_VC`. |
| PolicyVC | Every Tier 1 to 4 call (Request 2) by a Verified agent | One PolicyVC of the PolicyVC template, for the calling service (`serviceDid`), with the same agent DID and `ownerDid` as the Agent Cert. Trusted issuer, in date, not revoked. If missing or not valid: `NO_VALID_POLICY_VC`. |

The verdict returns the shared claims grouped by VC, and, on Request 2, the PolicyVC terms for the tool's tier and the `serviceVersion`. AVG does not check a call against the terms: the service applies them.
