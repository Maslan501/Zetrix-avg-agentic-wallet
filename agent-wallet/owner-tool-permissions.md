# Owner Tool Permissions

## **Tool Permissions per Service**

Lets the owner choose, for each service the agent uses, which tools the agent may call and the limits for each tool.

**Description**

New in Phase 1.5. Once AVG has verified the agent, the agent can use a service's tools within the service's own rules. The owner narrows this further, in chat, per service and per tool:

* **Enabled** (yes or no) for each tool.
* The tool's **owner settings**, for example the most per trade or a daily amount. The service defines these settings on its service card in the Zetrix Registry.

The agent walks the owner through the tools from Tier 0 to Tier 4, tool by tool, then shows a summary. Nothing is saved until the owner confirms it.

For a Verified agent, the owner's choices are issued as a **PolicyVC**: one per agent per service, on one template for every service. The agentic wallet MCP applies to MBI through x402 (zero fee) to issue it. Zetrix is the issuer, so the agent cannot forge it.

{% hint style="info" %}
A Tier 4 tool always needs the owner's yes in chat for each call, even when it is enabled. This cannot be switched off.
{% endhint %}

Two checks apply the owner's choices:

| Check | Where | What it does |
| --- | --- | --- |
| Pre-sign check | Agent wallet, outside the AI model | Before signing a protected call, checks the PolicyVC. A call outside it is stopped and nothing is sent (`POLICY_BLOCKED`). |
| Final check | Service | Applies the PolicyVC terms from AVG's [Signed Verdict](../api-specification/signed-verification-result.md) and counts daily limits from its own transaction history (`POLICY_LIMIT_EXCEEDED`). |

***

## **Business Rules**

**Setting Permissions**

| Rule | Detail |
| --- | --- |
| Tool list | When the agent first uses a service, it reads the service card in the Zetrix Registry: the tools by tier (endpoint path and description), each tool's owner settings, the service version and the PolicyVC `templateDID` (the same on every card). A tool that is not on the service card is not shown, and the service denies it. Recovery tools are shown to the owner as owner only; the agent has no setting for them and does not call them. |
| Default | Every tool starts as not enabled, including tools the service adds later. Nothing is enabled automatically. |
| Agent advises, owner decides | The agent explains each tool in plain words, Tier 0 to Tier 4. Example: _"GetOrderbooks only shows prices. Enable it?"_ If yes, it asks for each owner setting of the tool. The owner can set all tools or only some, one by one or in bulk. The rest stay not enabled. |
| All settings filled | When the owner enables a tool, the owner fills every owner setting the card lists for it. The wallet does not save the settings or ask for the PolicyVC until they are all filled. A tool with no owner settings needs only Enabled. |
| Summary | The agent shows a summary of all tools and settings. The PolicyVC is issued only after the owner confirms it. |
| Only the owner changes settings | The agent never changes a setting by itself. A prompt from a service or a web page never enables a tool. |
| View and change | The owner can ask at any time, for example _"show my permissions for Example Exchange"_ or _"disable Withdraw"_. The agent shows the exact change and saves it only after the owner says yes in chat, whether the change is stricter or looser. |
| Service rules still apply | Settings never widen what the service allows. If the service refuses a call, the refusal stands. |
| Storage | The owner's choices are kept in the PolicyVC in the agent's wallet, not on the agent host, so they survive a new agent host. |

**Tiers and Spending**

| Rule | Detail |
| --- | --- |
| Basic agents | An agent with only a Basic Agent Cert can use **Tier 0 tools only**. The owner enables them as usual; they are kept in the wallet only, with no PolicyVC. Tier 1 to 4 tools are always not enabled. If the owner asks for one, the agent explains it needs a Verified Agent Cert and offers to apply. |
| Spend tools | The wallet treats every Tier 3 and Tier 4 tool on the card as a spend tool. |
| Tier 3 | An enabled Tier 3 tool runs on its own, within its owner settings and amount limits. |
| Tier 4 | An enabled Tier 4 tool needs the owner's yes for **every** call. |
| Asking for approval (Tier 4) | The agent asks the owner **before** it calls the tool, so the 5-minute challenge does not run out while the owner answers. It shows the service name (from the Zetrix Registry), the tool and its key inputs, such as the amount and destination. Example: _"Example Exchange: withdraw RM 800 to ...1234. Go ahead?"_ A no, or no answer within 10 minutes, cancels the call (`APPROVAL_DECLINED`). If a challenge still expires after the yes, the agent gets a new one without asking the owner again. |
| Amount settings | Amount limits are owner settings the service defines per tool, for example the most per trade, a least and a most per order (two separate Number settings), or a daily amount. They use the currency the service set for the tool. They also limit Tier 4 calls the owner says yes to, because the service cannot see the owner's yes. For a bigger one-off spend, the owner raises the limit in chat first. |
| Amount in the challenge | For each Tier 3 or 4 call, the service puts the amount in the challenge, valued in the tool's currency. The wallet checks the owner's amount settings against it when the currency matches. If the service cannot value a spend in the tool's currency, it says so in the challenge and the agent asks the owner first. |
| Daily limits | A service may offer daily limits as owner settings on a Tier 3 or 4 tool. The service counts this agent's own calls per calendar day from its own transaction history. A call over the limit is refused (`POLICY_LIMIT_EXCEEDED`). The wallet does not count totals. |
| Limits across services | Not in Phase 1.5. Daily limits are per service, per tool and per agent. |

{% hint style="info" %}
**Known limitations in Phase 1.5**

* Daily limits are counted per agent DID. An owner with two agents gets each limit twice.
* If the service offers no amount setting on a Tier 3 tool, an enabled tool has no owner amount limit. Only the service's own rules apply.
* The currency is free text. The wallet compares it as written.
* Changes and Tier 4 approvals are a yes in chat. Anyone who controls the agent host could give that yes, skip the wallet's check or have a looser PolicyVC issued. A tool that is not enabled and the owner settings still hold at the service, because the service checks the PolicyVC terms in the verdict.
{% endhint %}

**Wallet Pre-Sign Check**

Before signing a protected call (Request 2), the wallet checks, outside the AI model:

| Check | Error |
| --- | --- |
| The wallet holds a PolicyVC for this service. | Nothing is sent; the agent asks the owner to set up the service first. |
| The PolicyVC is in date and not revoked. | `POLICY_BLOCKED` |
| The tool is enabled. | `POLICY_BLOCKED` |
| Each owner setting the wallet can check from the call is met, for example an amount limit or a pick-many list of trading pairs. | `POLICY_BLOCKED` |
| Tier 4: the owner said yes to this call, and the amount and destination match the challenge. | `APPROVAL_DECLINED` if the owner said no or did not answer |
| The agent's Agent Cert is not revoked or expired. | `AGENT_CERT_NOT_VALID` |
| The service is Active in the Zetrix Registry. | `SERVICE_NOT_ACTIVE` |
| Wallet BE answers, so the call can be signed. | `WALLET_BE_UNAVAILABLE` |

The wallet does not check daily limits; the service does. Tier 0 tools are not signed per call, but the wallet still never calls a Tier 0 tool that is not enabled. The wallet stops within 60 seconds of a revoke reaching the Zetrix chain.

**What the Service Does**

The service is the final check. It runs an action only if both its own tier rules (the service floor) and the PolicyVC terms in AVG's verdict (the owner ceiling) allow it. It checks, in this order:

| Step | Check |
| --- | --- |
| 1 | The tool is in the owner's list for its **current** tier and is enabled. Else the call is refused. |
| 2 | Each owner setting is met: amount limits, the owner's lists, and daily limits against its own history (`POLICY_LIMIT_EXCEEDED`). |
| 3 | It runs each `actionId` at most once. |

AVG passes the PolicyVC terms through in the verdict; it does not check them against the owner-settings schema. The service refuses the call if a setting the tool needs is missing or of the wrong type. The service SDK does this check.

***

## **Service Changes Its Tools**

The PolicyVC records the service card version it was built from. When the card shows a higher version, the wallet compares the tools. It asks the owner to go through the settings again **only** when:

* a tool was added or removed, or
* a tool's tier, endpoint path or owner settings changed.

A higher version with no tool change (for example a new contact or description) needs nothing from the owner. The current PolicyVC stays.

Until the owner confirms the updated settings, the old PolicyVC applies:

| Change | Effect until the owner confirms |
| --- | --- |
| New tool | Not enabled. |
| New owner setting on an enabled tool | No value yet. The wallet does not call that tool until the owner fills it. |
| Tool moved to another tier | Not in the owner's list for its new tier. The service treats it as not enabled. |

***

## **PolicyVC Lifecycle**

| Event | What happens |
| --- | --- |
| First setup | Issued when the owner first confirms the summary. Verified agents only. |
| Owner changes a setting, or confirms updated settings after a service change | The old PolicyVC is revoked **first**, then the new one is issued. So no valid PolicyVC allows more than the owner's newest settings. |
| Only the end date changes | The new PolicyVC is issued **first**, then the old one is revoked. |
| New Verified Agent Cert that ends later | The wallet asks MBI for a new PolicyVC for each service whose PolicyVC is still valid, with the same settings and the new end date. |
| Verified Agent Cert replaced | The PolicyVCs are not revoked. The settings carry over and the end date moves to the new Agent Cert. The agent tells the owner which permissions carried over, per service, and the owner can reply to change them. |
| A Verified Agent Cert is revoked and another valid one is left | The PolicyVCs stay. Each one that ends later than the latest remaining cert is re-issued with that end date. |
| No valid Verified Agent Cert left | The wallet asks MBI to revoke each PolicyVC. See [Owner Revokes a Credential](owner-revokes.md). |
| Only an Identity VC is revoked | No change to the PolicyVCs. |
| Service delisted | The PolicyVC is not revoked. The wallet checks the service is Active before every call, and AVG refuses a delisted service. |
| Expired or revoked PolicyVC | Never renewed. The owner sets that service up again. |
| Tier 4 approval | Does not make a new PolicyVC. |

| Failure | What happens |
| --- | --- |
| MBI does not issue or revoke | The wallet retries after 1, 5 and 15 minutes, then tells the owner. |
| Old PolicyVC revoked, new one not issued yet | The agent has no valid PolicyVC for that service. AVG returns `NO_VALID_POLICY_VC`. The agent tells the owner the service can be used again once the new settings are ready. |
| Old PolicyVC cannot be revoked | The new one is not issued and the change does not apply. The agent tells the owner to try again later. |

***

## **Owner Setting Types**

The service defines each owner setting in the Zetrix Registry Admin. The Zetrix Registry stores it on the service card as JSON Schema, and the owner's value is written in the PolicyVC. Every setting also carries a `description` and is listed under its tool by its key.

| Type | On the service card (JSON Schema) | Owner value in the PolicyVC |
| --- | --- | --- |
| Number | `{"type":"number"}`. A currency unit adds `"x-unit":"currency"` and `"x-currency"` (mandatory), e.g. `"MYR"`. For a minimum and a maximum, use two Number settings. | `500` |
| Yes or No | `{"type":"boolean"}` | `true` |
| Pick one | `{"type":"string","enum":["BUY","SELL"]}` | `"BUY"` |
| Pick many | `{"type":"array","items":{"type":"string","enum":["BTCMYR","ETHMYR"]},"uniqueItems":true}` | `["BTCMYR","ETHMYR"]` |
| Text | `{"type":"string"}` | `"any text"` |
| Text list | `{"type":"array","items":{"type":"string","format":"email"},"maxItems":5}`. No format means any text; phone uses `"format":"phone"`. | `["a@example.com"]` |
| Date | `{"type":"string","format":"date"}` | `"2026-12-31"` |

{% hint style="info" %}
The exact field names on the service card are set by the Zetrix Registry. The shape above is the agreed one.
{% endhint %}

**Field Validation**

| Field | Rule | Mandatory |
| --- | --- | --- |
| Enabled | Per tool: yes or no. Default no, including tools the service adds later. Basic agents: Tier 1 to 4 tools are always no. | Yes |
| Approval answer | Tier 4 calls only. Yes or no in chat. No answer within 10 minutes counts as no. | Yes |
| Owner setting values | Number: one value. Pick one or pick many: from the service's options. Text and text list: within the card's limits and format. Date: `YYYY-MM-DD`. | Yes, for every setting of an enabled tool |

***

## **PolicyVC**

Issued by Zetrix (MBI) when the agentic wallet MCP asks. One per agent per service, on one template for every service. What differs per service is inside `tier0` to `tier4`. It holds no personal data and no spend totals. See also [VC Templates](../vc-templates.md).

| Key | Description |
| --- | --- |
| `credentialSubject.id` | The agent's DID (did:zid), the same as on its Agent Cert. |
| `validUntil` | Never later than the latest `validUntil` of the agent's valid Verified Agent Certs. |
| `ownerDid` | The same value as on the agent's Verified Agent Cert and Identity VCs. AVG checks it matches. |
| `serviceDid` | The service's did:zid. The PolicyVC is valid only for this service. |
| `templateId` | The PolicyVC template ID (`templateDID` from the service card). |
| `serviceVersion` | The service card version the settings were built from. Passed to the service in the signed verdict. |
| `tier0` | JSON text. Tier 0 tools, each with `tool`, `endpoint` and `enable`. No owner settings. Kept to record the owner's choice; Tier 0 calls carry no PolicyVC. |
| `tier1` to `tier4` | JSON text, one attribute per tier. Each tool with `tool`, `endpoint`, `enable` and `policy` (the owner's value for each owner setting, by key). A tool missing from its current tier counts as not enabled. |

On a protected call (Tier 1 to 4) a Verified agent puts its PolicyVC for that service in the VP. The VP shows only the tier the service asks for. AVG checks it and puts the terms for that tier, with the service version, in the verdict. Tier 0 calls carry no PolicyVC.

**Example:** `tier3` attribute *(JSON text)*

```json
[
    {
        "tool": "PlaceOrder",
        "endpoint": "/v1/order",
        "enable": true,
        "policy": {
            "tradeAmountMin": 10,
            "tradeAmountMax": 500,
            "dailyTransactionAmount": 2000,
            "pair": ["BTCMYR", "ETHMYR"]
        }
    }
]
```

***

## **Outcomes**

| Situation | Behaviour |
| --- | --- |
| Owner enables a tool and confirms the summary | A new PolicyVC is issued. The agent uses the tool within its settings. |
| Tool not enabled | The agent does not call it and tells the owner. The owner can enable it in chat. |
| Call outside the owner's settings | Wallet stops it before signing (`POLICY_BLOCKED`). Nothing is sent. The agent tells the owner the limit and that it can be changed in chat. |
| Tier 4 call | The agent asks the owner first. Called only after a yes. |
| Owner says no or does not answer in 10 minutes | Call cancelled (`APPROVAL_DECLINED`). |
| Over a daily limit | Service refuses (`POLICY_LIMIT_EXCEEDED`). The agent tells the owner. |
| No PolicyVC yet at a Request 2 challenge | Nothing is sent. The agent asks the owner to set up this service first. |
| Agent Cert revoked or expired | Wallet does not sign or call (`AGENT_CERT_NOT_VALID`). |
| Service suspended or delisted | Wallet does not call it (`SERVICE_NOT_ACTIVE`). |
| Wallet BE not reachable | Nothing is signed; the tool cannot be used right now (`WALLET_BE_UNAVAILABLE`). |
| Basic agent asks for a Tier 1 to 4 tool | Stays not enabled. The agent offers to apply for a Verified Agent Cert. |

See [Result and Error Codes](../api-specification/result-and-error-codes.md) for every code.
