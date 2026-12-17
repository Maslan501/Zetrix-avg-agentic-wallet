# Apply for Verified Agent Cert

The owner's agent applies for a Verified Agent Cert, and the owner confirms they are the owner through ZVG, with **MyDigital ID** or with **Onfido** (MyKad or passport). The agent can then prove to services that it belongs to a real, verified person, and the owner's identity details are shared only when the owner agrees.

Each owner check issues **two VCs** to the agent wallet, as a pair:

| VC | What it holds |
| --- | --- |
| **Verified Agent Cert** (template 2.0.0) | `agentName`, `ownerVerified`, `ownerDid`, `ownerType` and the evidence fields of the owner check. **No personal data.** |
| **Identity VC**: National ID VC or Passport VC (template 1.0.0) | The owner's details from the document used: owner name, document number, date of birth, issuing country and document expiry date. |

Full field definitions are in [AVG VC Templates](../vc-templates.md).

{% hint style="info" %}
In Phase 1.5 the owner check is MyDigital ID (National ID, Malaysia) or Onfido: National ID (Malaysia only) or Passport (any country in the Onfido passport list). The fee is zero.
{% endhint %}

## **Flow**

| Step | Actor | Action |
| --- | --- | --- |
| 1 | Owner | Asks the agent to get verified. |
| 2 | Agent | If the agent already holds a pair, it says which pairs it holds and asks: add another document, or replace a pair? (see **Replace a Pair** and **Add Another Document** below). |
| 3 | Agent | Asks the owner for the agent name, runs the price check and shows the price (0 in Phase 1.5). The owner confirms. |
| 4 | Agent | Sends a session request to SSIVC, signed with the agent key through Wallet BE + HSM. |
| 5 | SSIVC | Checks the signature and timestamp, asks MBI whether the agent name is free, starts the owner check on ZVG, and returns a session ID and the ZVG link. |
| 6 | Agent | Sends the owner the ZVG link. Nothing else. |
| 7 | Owner | Opens the link and picks the ID issuer on ZVG. **MyDigital ID:** scans the QR code and approves in the MyDigital ID app. **Onfido:** picks the document once inside Onfido, takes photos of the document and a face video. |
| 8 | ZVG | Sends SSIVC a signed webhook with the check facts: result, provider, method and date, document type and issuing country, and the document data. |
| 9 | SSIVC | Checks the result is Success, a National ID through Onfido is from Malaysia, and every mandatory field is there. Maps the facts to the VC fields and sets the assurance level. |
| 10 | SSIVC | Asks MBI to issue the Verified Agent Cert, then the Identity VC, to the agent's public key. |
| 11 | Agent | When the owner says they are done, checks the session status. When issued, signs a download request through Wallet BE + HSM, downloads its VCs from MBI, picks the two VCs with the returned credential IDs, checks both have the agent DID as subject and the same `ownerDid`, and stores them. |

## **Business Rules**

| Rule | Detail |
| --- | --- |
| Who issues | The agent applies to SSIVC, not MBI. SSIVC runs the owner check through ZVG and asks MBI to issue both VCs. MBI is the only issuer. |
| Before any request | The wallet asks for the agent name, runs the price check and shows the price. The owner confirms before any request is sent. Agent purpose is no longer asked for a Verified request. |
| Owner picks on ZVG | The agent only sends the ZVG link. The owner picks the ID issuer (MyDigital ID or Onfido) on ZVG and, for Onfido, the document inside Onfido. SSIVC reads the ID issuer, ID type and issuing country from the ZVG result. |
| Signed request | The session request holds the public key, address and timestamp, agent name, owner type, `ownerDid` and `ownerConsent` = `true`. For a replace only, it also holds `revoke_id` and `revoke_reason`. SSIVC rejects it if the signature is invalid or the timestamp is older than 5 minutes. No session opens. |
| Owner check | The wallet never talks to MyDigital ID or Onfido; only SSIVC and ZVG do. Onfido runs its document, watchlist and face checks and gives a final decision: Approve = Success, Decline = Failed. No one checks the result by hand. Cancel, expiry and technical errors issue nothing. |
| Fee | Price is 0 in Phase 1.5. When the price is 0 the wallet skips the payment steps and opens the session directly. No money is charged. One fee covers both VCs. |
| Agent name | SSIVC asks MBI whether the name is free before opening the session. A taken name is rejected, with no charge. MBI checks again at issue. |
| `ownerDid` | The wallet makes one random `ownerDid` per agent and sends it in the signed request. The same value goes on every Agent Cert, Identity VC and PolicyVC of the agent. It holds no personal data. AVG returns it to the service in the verdict. It is not offered as a claim. |
| Evidence fields | On the Verified Agent Cert: `evidenceProvider` (`mydigitalid` or `onfido`), `evidenceMethod`, `evidenceAssuranceLevel`, `evidenceDate`, and `ownerVerified` = `true`. They describe the owner check, not the person, so they are shared by default. A service can see the ID issuer in the first challenge without any personal VC. |
| Assurance level | Set by Zetrix per ID issuer, not by the service or owner. MyDigital ID = `HIGH`. Onfido = `HIGH`. SSIVC sets these fields itself and ignores any the agent sends. |
| Personal data | Only on the Identity VC. Personal claims are not shared by default. They are shared only when the service is approved to ask for them and the owner agrees. |
| National ID through Onfido | Must be issued by Malaysia (`MYS`). Any other country: nothing is issued or revoked (`DOCUMENT_NOT_ACCEPTED`). |
| Mandatory fields | SSIVC checks every mandatory field is there before it revokes an old pair or asks MBI to issue. A field missing: nothing is issued or revoked; the session shows issue failed. |
| Both or none | SSIVC asks MBI for the Agent Cert first, then the Identity VC. Temporary failures are retried. If a step still fails, SSIVC revokes the Agent Cert already issued, the session shows issue failed, and nothing is stored in the wallet. If that revoke also fails, SSIVC revokes it first on the agent's next request. The owner applies again with a new owner check. |
| Session | One open session per agent. A new signed request closes any open one. If the owner never approves, no VC is issued. |
| Owners without MyDigital ID | Can get a Verified Agent Cert through Onfido: with a passport, or, for Malaysians, with their MyKad. Owners with neither can get a Basic Agent Cert only. |

## **One Pair per ID Type**

| Rule | Detail |
| --- | --- |
| Limit | The wallet holds at most one Verified Agent Cert and one Identity VC per ID type (`ownerIdType`), whatever the ID issuer. Phase 1.5 has two ID types, so at most two pairs: National ID and Passport. |
| Same agent | All pairs of an agent share the same agent DID and `ownerDid`, and keep the agent's existing agent name. |
| Who checks | Only MBI checks for an existing pair (VC Unique on `id` = agent name + ID type, for example `alpha-bot:PASSPORT`). |
| Identity VC expires or is revoked | The Verified Agent Cert stays valid. A service that needs an Identity VC gets `NO_VALID_IDENTITY_VC` until the owner gets a new one. Services that need only a Verified Agent Cert, and Basic-level services, are not affected. |
| VCs kept in the wallet | Expired and revoked VCs stay in the wallet, marked Expired or Revoked, and are never shown to services. An expired VC is dropped once a new Identity VC of the same type is issued. |

## **Replace a Pair**

Before anything is sent, the agent tells the owner which pairs it holds and asks: add another document, or replace a pair? On replace, if the agent holds two pairs, the owner picks one. The agent confirms, for example: "Your National ID pair will be replaced by the document you verify next. Continue?" If the owner says no, the agent stops: no request is sent and no ZVG link is given.

| Step | Detail |
| --- | --- |
| Request | The wallet sends `revoke_id` with both VC IDs of the chosen pair (Agent Cert and Identity VC), and `revoke_reason` = `Replaced`. The owner is not asked for a reason. SSIVC checks both VC IDs were issued to this agent DID and are one pair. Else: `REVOKE_ID_NOT_VALID`, nothing is revoked or issued. |
| Same ID type | After the owner check passes, SSIVC revokes the old pair first (Agent Cert first), then issues the new pair. It revokes even if the old pair has expired. If the revoke fails, nothing is issued, the old pair stays valid and the owner can try again. |
| Another ID type | SSIVC issues the new pair first, then revokes the chosen pair. If that revoke fails, the chosen pair stays valid and the agent tells the owner, who can revoke it from chat. If the agent already holds the new ID type, MBI refuses the new Agent Cert: `REPLACEMENT_NOT_CONFIRMED`, nothing is issued or revoked. |
| No `revoke_id` | If the agent already holds that ID type and the request has no `revoke_id`, MBI refuses the new Agent Cert: `REPLACEMENT_NOT_CONFIRMED`. To swap, the owner applies again and says yes to replace. |
| New issue fails after a same-type revoke | The agent has no pair of that type. It tells the owner to apply again: add another document if another valid Verified Agent Cert is left, else a new Verified Agent Cert. |

The owner can also revoke a pair from chat. See [Owner Revokes a Credential](owner-revokes.md).

## **Add Another Document**

| Rule | Detail |
| --- | --- |
| Who can add | An agent with a valid Verified Agent Cert can get another pair for an ID type it does not hold yet. A Basic agent cannot; it applies for Verified first. |
| Both types held | If the agent already holds National ID and Passport pairs, it does not offer add. It offers replace or revoke. |
| Flow | The owner asks in chat (for example "add my passport"). The wallet sends a signed request with no `revoke_id` and no ID type; the owner picks the document on ZVG. MyDigital ID or Onfido for National ID, Onfido for Passport. |
| Result | MBI issues a new Verified Agent Cert (for example `evidenceProvider` = `onfido`) and its Identity VC, with the same agent DID and `ownerDid`. The existing pair stays as it is. |
| Type already held | MBI refuses it: `REPLACEMENT_NOT_CONFIRMED`. To swap, the owner chooses replace. |

{% hint style="warning" %}
**Known limitations in Phase 1.5.** The owner check for a replace or an add is not matched to the current owner, and a new document is not compared with the documents the agent already holds. A person who controls the agent host could pass the check with their own ID. This is accepted for the Phase 1.5 sandbox only and must be closed before any live use with real money.
{% endhint %}

## **Validity and Reminders**

| VC | Validity |
| --- | --- |
| Verified Agent Cert | 12 months, set by MBI. It cannot be renewed; the owner applies again (replace). |
| National ID VC | The document expiry date from MyDigital ID or Onfido, if returned. If empty (MyKad has none): 12 months. |
| Passport VC | The passport expiry date from Onfido. If empty: 12 months. |

* The wallet reminds the owner 30 days before an Identity VC expires.
* The wallet reminds the owner 30 days before a Verified Agent Cert expires, and again on the day. If it is the agent's last valid Verified Agent Cert, the reminder says to replace it before it expires to keep the tool permissions. Expired PolicyVCs are not renewed.

## **Outcomes**

| Situation | Result |
| --- | --- |
| Owner check passes (MyDigital ID) | MBI issues a Verified Agent Cert with `evidenceProvider` = `mydigitalid`, `evidenceAssuranceLevel` = `HIGH`, and a National ID VC with `issuingCountry` = `MYS`. |
| Owner check passes (Onfido) | MBI issues a Verified Agent Cert with `evidenceProvider` = `onfido`, `evidenceAssuranceLevel` = `HIGH`, and a National ID VC or Passport VC. |
| Name already taken | Rejected before the session starts, no charge. The owner picks another name. |
| Invalid signature or stale timestamp | Rejected; no session opened. |
| Owner has not finished | The agent tells the owner it is not finished yet. |
| Owner check declined, cancelled or expired | No VC issued, nothing revoked. The agent tells the owner the check failed. |
| `DOCUMENT_NOT_ACCEPTED` | A National ID checked through Onfido was not issued by Malaysia. Nothing is issued or revoked. |
| `REPLACEMENT_NOT_CONFIRMED` | MBI refused the new Agent Cert because the agent already holds a pair of this ID type: the request had no `revoke_id`, or the owner chose to replace one pair but verified the type of the other pair. Nothing is revoked or issued. |
| `REVOKE_ID_NOT_VALID` | A VC ID in `revoke_id` was not issued to this agent DID, or the two VC IDs are not one pair. Nothing is revoked or issued, and no ZVG link is given. |
| Issue failed | A mandatory field was missing, a revoke failed, or MBI could not issue both VCs. Nothing is stored in the wallet. The owner applies again. |
