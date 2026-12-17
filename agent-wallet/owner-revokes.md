# Owner Revokes a Credential

## **Revoke from Chat**

Lets the owner revoke the agent's Verified Agent Cert or one of its Identity VCs, from chat, so an agent the owner no longer wants or trusts stops passing checks.

**Description**

New in Phase 1.5. The owner asks the agent in chat and confirms. The agent then sends a revoke request, signed with its own key, to SSIVC. SSIVC checks the request and asks MBI to revoke. The status goes to the Zetrix chain.

* Revoking a Verified Agent Cert also revokes the Identity VC issued with it. The wallet sends both VC IDs.
* When the agent has no valid Verified Agent Cert left, its PolicyVCs are revoked too. See [Owner Tool Permissions](owner-tool-permissions.md).
* Revoking one Identity VC revokes only that one.

AVG does not change: it already reads revoked status on the Zetrix chain, so a revoked credential fails its next check. A revoke does not stop the owner from getting a new Agent Cert later.

{% hint style="info" %}
A lost agent cannot be revoked from chat in Phase 1.5. Revoke in the MyID app comes in Phase 2.
{% endhint %}

***

## **Business Rules**

| Rule | Detail |
| --- | --- |
| What can be revoked | A Verified Agent Cert, always together with its Identity VC (the pair), or one Identity VC on its own. There is no "Agent Cert only". |
| Revoke from chat | The owner asks the agent (e.g. _"revoke my passport VC"_). The agent lists the VCs it holds, with no personal data. The owner picks one and gives a reason. |
| Owner confirms | **Agent Cert:** the agent tells the owner that its Identity VC, and any PolicyVC, will also be revoked, and that this cannot be undone. **Identity VC:** the agent names the one VC and says it cannot be undone. Nothing is revoked without the owner's yes in chat. |
| Signed request | The agent signs the revoke request with its key (Wallet BE + HSM) and sends it to SSIVC with the exact VC IDs: for a pair, both VC IDs with the Agent Cert first; for an Identity VC, that one VC ID. |
| Request check | SSIVC checks the signature on the request and that each VC ID was issued to this agent DID. If either check fails, nothing is revoked. |
| Order | MBI revokes the VC IDs in the order sent. For a pair, the Agent Cert first. |
| Result | SSIVC returns the agent DID and the revoked VC IDs to the wallet. |
| PolicyVCs | After a revoke from chat, the wallet checks whether the agent has a valid Verified Agent Cert left. **None left:** it asks MBI to revoke each PolicyVC. **One left:** it re-issues each PolicyVC that ends later than that cert, with the cert's end date. Revoking only an Identity VC does not change the PolicyVCs. |
| Partial failure | If an item fails, SSIVC retries after 1, 5 and 15 minutes. Items already revoked stay revoked. |
| Wallet state | The wallet reads VC status on the Zetrix chain once a day and before each use. It marks revoked VCs Revoked and stops using them at once. |
| Revoked by someone else | If the wallet finds a Verified Agent Cert revoked outside chat (e.g. by Zetrix), it applies the same PolicyVC rules. |
| After a revoke | The agent may keep using another valid Verified Agent Cert that meets the service's needs. If none is left, the wallet signs and calls nothing (`AGENT_CERT_NOT_VALID`). The agent tells the owner which services may now need a new Verified Agent Cert or Identity VC. |
| No undo | A revoked VC cannot be restored. The owner applies again: see [Apply for Verified Agent Cert](apply-verified-agent-cert.md). |
| Replace is different | When the owner replaces a pair through a new owner check, the PolicyVCs are kept and carry over. See [Apply for Verified Agent Cert](apply-verified-agent-cert.md). |
| Audit | SSIVC logs the agent DID, VC IDs, reason, time and result. No claim values. |

{% hint style="info" %}
**Known limitation:** anyone who controls the agent host can revoke the agent's own VCs. They cannot misuse the VCs this way. The worst case is that the owner must apply again.
{% endhint %}

**Basic Agent Cert**

A Basic Agent Cert has no verified owner. It is revoked by the agent's own signed request to MBI, with no owner check. The agent still asks the owner to confirm in chat, because it cannot be undone.

***

## **Field Validation**

| Field | Rule | Mandatory |
| --- | --- | --- |
| VC to revoke | Picked by the owner in chat: a Verified Agent Cert (sent with its Identity VC) or one Identity VC. | Yes |
| Revoke reason | One of: Lost or stolen device, Agent hacked or misbehaving, No longer needed, Details wrong, Other. | Yes |
| Other reason | Free text, 5 to 200 characters, trimmed, no emojis. Mandatory when Other is picked. | No |

***

## **Outcomes**

| Situation | Behaviour |
| --- | --- |
| Owner revokes one Identity VC | Only that Identity VC is revoked. The Agent Cert, other Identity VCs and the PolicyVCs stay valid. |
| Owner revokes a pair, another Verified Agent Cert is left | The Agent Cert, then its Identity VC, are revoked. The PolicyVCs stay, re-issued with a shorter end date where needed. |
| Owner revokes the last pair | The Agent Cert, then its Identity VC, then every PolicyVC are revoked. The wallet stops signing and calling protected tools. |
| Owner does not confirm | Nothing is revoked. |
| VC ID not issued to this agent, or bad signature | SSIVC refuses the request. Nothing is revoked. |
| One item fails in MBI | SSIVC keeps retrying that item. Items already revoked stay revoked. |
| Revoked Identity VC used in a VP | AVG returns a signed DENY with `NO_VALID_IDENTITY_VC` if no other valid Identity VC matches. |
| Revoked Agent Cert used in a VP | AVG returns a signed DENY with `CREDENTIAL_REVOKED`. |
| Basic Agent Cert | Revoked by the agent's signed request to MBI. No owner check. |

See [Result and Error Codes](../api-specification/result-and-error-codes.md) for every code.
