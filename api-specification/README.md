# API Specification

{% hint style="info" %}
This documentation describes **AVG 1.2.0 (Phase 1.5)**. The legacy calls at the end of the reference are the old **AVG 1.1.0** flow.
{% endhint %}

AVG exposes a REST API that **only the service backend calls**. The agent never calls AVG: it answers the service, and the service asks AVG to check the answer. The full endpoint reference, with request and response schemas, code samples and **Test it**, is generated from the AVG OpenAPI specification and listed under this section: **Challenge**, **Verification**, **Server**, **Logs**, the legacy section and **Models**. You can also download the specification from **Download OpenAPI spec**.

| Caller | Authenticates with | Reference pages |
| --- | --- | --- |
| Service backend (hosted AVG) | AVG API key, `Authorization: Bearer <key>` | **Challenge**, **Verification**, **Logs** |
| Anyone | No API key | **Server**: health and the verdict keys |

AVG answers every check with a **verdict signed with AVG's own key** (ES256). The service checks it with AVG's published keys. There is no shared signing secret. The verdict comes back in the `POST /v1/verify` answer. A hosted AVG sends no callback; a Local AVG can optionally also post the verdict to a URL you set. See [Signed Verdict](signed-verification-result.md).

## **Base URL**

| Environment | Base URL |
| --- | --- |
| Production | `https://avg.zetrix.com` |
| UAT (development and testing) | `https://avg.myegdev2.com` |

## **Endpoint Summary**

| Method | URL | Caller | Description |
| --- | --- | --- | --- |
| POST | `/v1/challenge` | Service | Create a one-time challenge for one call of an agent. AVG stores it and does not sign it. |
| POST | `/v1/verify` | Service | Send AVG the challenge id and what the agent sent. AVG checks it and answers with the signed verdict, ALLOW or DENY, in the same call. |
| GET | `/.well-known/jwks.json` | Anyone | The public keys that verify the verdict (JWK Set, ES256). |
| GET | `/health` | Anyone | Server health, including the Zetrix chain state: `up`, `down` or `trial`. |
| GET | `/v1/logs` | Service | Read the service's own verification records from the last 30 days. Hosted AVG only. |

## **The Flow**

1. An agent calls a tool of your service, with the `actionId` of the call in the `X401-ACTION-ID` header.
2. **Your backend** asks AVG for a challenge (`POST /v1/challenge`), naming the tool's tier.
3. Your service answers `401` with the challenge and the address of your own proof endpoint in the `PROOF-REQUEST` header (x401).
4. The agent checks your service in the Zetrix Registry, builds one presentation (VP), signs the hash of the **whole** challenge, and posts the VP, its proof and the challenge id to your proof endpoint.
5. Your backend sends AVG the challenge id and what the agent sent (`POST /v1/verify`). AVG checks it and answers with a **signed verdict**, ALLOW or DENY.
6. Your backend checks the verdict with AVG's keys (`GET /.well-known/jwks.json`) and that its challenge id and `actionId` are this call's.
7. On ALLOW your service gives the agent a **proof token**. The agent calls the tool again with the token in the `PROOF-RESPONSE` header, and your service checks its own token (no AVG call). On DENY your service refuses with the reason.

The flow is the same with or without the service SDK.

## **Risk Tiers**

Every challenge names the risk tier of the tool the agent is calling. What a tier accepts (which Agent Cert, whether an Identity VC is needed, the claims ceiling, a minimum age) is set up in AVG for each tier.

| Tier | Meaning | The challenge asks for |
| --- | --- | --- |
| 0 | Public view | A Basic or Verified Agent Cert accepted for Tier 0. Public data only: no `actionId` in the challenge, no identity requirement, no extra claims, no age check, no PolicyVC (**Request 1**). |
| 1 | Account view | The `actionId` of the call, a Verified Agent Cert, an Identity VC if the tier needs one, and the service's PolicyVC (**Request 2**). |
| 2 | Account change | As Tier 1. |
| 3 | Transact | As Tier 1, plus the call `amount` and currency (or `{ "valued": false }`). |
| 4 | Irreversible | As Tier 3, plus the `destination` if the tool has one. Ask for a **fresh challenge for every Tier 4 call**. The owner approves every Tier 4 call in chat. |
| Recovery | Owner only | Never offered to agents. The service must deny Recovery tools to any agent. |

The Basic Agent Cert is accepted at Tier 0 only; Tiers 1 to 4 need a Verified Agent Cert. A request can only **narrow** what the tier accepts. Asking for more is refused: claims over the tier's ceiling (`CLAIMS_NOT_ALLOWED`), a wider Agent Cert (`CREDENTIAL_REQUIREMENT_TOO_LOW`), or wider ID types or issuing countries (`IDENTITY_REQUIREMENT_NOT_ALLOWED`).

## **Claims**

| Claims | Rule |
| --- | --- |
| `agentName`, `ownerVerified`, `evidenceProvider`, `evidenceAssuranceLevel`, `evidenceDate` | Default claims of the Verified Agent Cert. A Verified agent always shares all five, with no owner consent, whatever the request names. They never count against the tier's ceiling. |
| `agentName` | The only claim a Basic Agent Cert shares. A Basic cert has no owner details. |
| Identity claims (from the Identity VC: National ID VC or Passport VC) | The only extras. Asked for per request, within the tier's ceiling and what the service was approved for. With no claims named, you get the five Agent Cert claims plus the tier's default identity claims. |
| `ownerIdType` | Always shown by an Identity VC. Withheld: DENY `MISSING_CLAIMS`. |
| `ageOver<N>` | The age check: **not available yet** (turning the date of birth into an age is not in Phase 1.5). When available, a tier set up with a minimum age always gets it in the challenge (`ageCheck`). The agent proves it with a range proof; the date of birth itself is never asked, returned or logged. |
| `ownerDid` | Must be shown by a Verified Agent Cert at every tier. It is not a claim you ask for; the verdict returns it in its own field. |

A presentation that shows a claim the challenge did not ask for is a DENY `CLAIMS_NOT_ALLOWED`. Claim keys use the attribute names of the [AVG VC Templates](../vc-templates.md).

## **Limits**

Limits use a sliding window: the call over the limit inside any 60 seconds is refused with `429 RATE_LIMITED` and a `Retry-After` header (seconds).

| Limit | Rule |
| --- | --- |
| Per service | 60 calls a minute to `POST /v1/challenge` and, counted **separately**, 60 to `POST /v1/verify`, so checking answers never uses up the allowance for new challenges. Another number can be set when the service is approved. A wrong API key does not use up the allowance, and a call refused because AVG is down is not counted. |
| Per client address | 120 calls a minute on each of `POST /v1/challenge`, `POST /v1/verify`, `GET /v1/logs` and `GET /.well-known/jwks.json`. This check runs first, before the API key is read. |
| Zetrix chain down | After three failed chain reads in a row, AVG refuses **new** challenges and **new** verifications with `503 VERIFIER_UNAVAILABLE` and `Retry-After`. An open challenge is kept and not used up, so the service **fails closed** (no verdict, no pass) and can send the same call again later. After 30 seconds AVG lets calls through again as a trial. |

## **Hosted AVG and Local AVG**

Both serve the same `POST /v1/challenge`, `POST /v1/verify`, `GET /.well-known/jwks.json` and `GET /health`, with the same bodies.

| | Hosted AVG | Local AVG |
| --- | --- | --- |
| Where it runs | Run by Zetrix for every service | Inside the service's own network. Must not be reachable from the internet. |
| API key | Required on `/v1/challenge` and `/v1/verify` | None (no `401`, no `403`) |
| Verdict `aud` | Your service id (`svc_...`). Never sent in a request: you only compare it | The service name in the Local AVG's config file. Never sent either |
| Logs | `GET /v1/logs` | No `GET /v1/logs`; an optional log file instead |
| Callback | None. The verdict comes back in the `POST /v1/verify` answer | Optional. If the operator sets `callback.url`, the Local AVG also posts each verdict to it (see [Local AVG Callback](#local-avg-callback-optional)). No URL: none |
| Limits | Per service | For the whole Local AVG (one service) |
| `GET /health` | `mode: hosted` | `mode: self-hosted`, plus the service name |

## **Local AVG Callback (Optional)**

A hosted AVG sends no callback. A **Local AVG** can also push each signed verdict to your service, if you set `callback.url` in its config file (or the environment variable `AVG_CALLBACK_URL`, which wins). **No URL, no callback.**

| Item | Rule |
| --- | --- |
| What is sent | `POST <callback.url>` with `Content-Type: application/json` and the body `{"challengeId": "...", "verdict": "<the compact ES256 JWS, exactly as POST /v1/verify returned it>"}`. No other claim, no secret, no signature header |
| When | For every verdict that was returned (ALLOW and DENY), after the challenge is used up. **Never** for a refused proof (`400`), an unreadable chain (`503`) or a challenge that was already used |
| What the receiver does | Check the verdict with the keys at `GET /.well-known/jwks.json`, exactly as for the answer of `POST /v1/verify`, and ignore a repeat of the same `challengeId` (the verdict's `jti`) |
| Never in the way | It runs in the background. A slow, dead or failing callback never holds up, changes or repeats the verification: you already have the verdict in the answer |
| Delivery | One attempt gets 5 seconds. A `2xx` is delivered. Anything else (a redirect too; redirects are not followed) is a failed attempt, tried again after 5 seconds, 30 seconds and 2 minutes (four attempts), then `CALLBACK_FAILED` in the Local AVG's log file. A waiting retry is kept in memory only: a restart loses it |
| Where it may go | `https` only; no user name or password in the URL; no fragment. By default a private or local address is refused (a Local AVG calls a service inside its own network, so the operator sets `callback.allowPrivateAddresses` to `true`). Link-local (cloud metadata), "this network", multicast and reserved space stay refused |
| Body size | A body over 128 KB is not sent |
| Where to see the result | The Local AVG's own log file (if `activityLog.file` is set): a `callback` line with the challenge id and `Delivered` or `CALLBACK_FAILED:<code>`. Not in `GET /v1/logs` (a Local AVG has none) |

## **x401 Headers**

| Header | Direction | Content |
| --- | --- | --- |
| `PROOF-REQUEST` | Service to agent, in the `401` answer | base64url JSON: `{"x401Version": 2, "challenge": { ... }, "proofEndpoint": "https://..."}`. `challenge` is the challenge **exactly as AVG returned it** from `POST /v1/challenge`, nested and unchanged (camelCase), because the agent signs a hash of it. It carries the tier, the `actionId` (Request 2), the call amount (Tier 3 and 4) and destination (Tier 4). No AVG address. |
| `PROOF-RESPONSE` | Agent to service, when it calls the tool again | `{"x401Version": 2, "challengeId": "...", "proofToken": "..."}` |
| `X401-ACTION-ID` | Agent to service, on every tool call | The `actionId` (a UUID the wallet makes for the call). The service refuses a call without it (`ACTION_ID_MISSING`) and runs each one at most once. |

* The proof endpoint must be HTTPS and on the domain of the service's verified endpoints. The wallet refuses any other (`PROOF_ENDPOINT_NOT_VERIFIED`).
* After an ALLOW the proof endpoint returns the proof token and when it expires.

| Proof token | Rule |
| --- | --- |
| Tier 0 | Reusable until it expires (default 15 minutes, settable from 5 to 30), tied to the agent DID. |
| Tier 1 to 4 | Single use, expires after 2 minutes, tied to the agent DID and `actionId`, and only for the same tool, amount and destination. |
| Invalid | Missing, expired, already used, or for another call or agent: refuse with `PROOF_TOKEN_INVALID`. The agent asks for a new challenge with the same `actionId`. |

## **What the Service Must Do**

* Deny any tool that is not on its approved tool list (`TOOL_NOT_LISTED`), and deny Recovery tools to agents.
* Refuse a call with no `actionId` (`ACTION_ID_MISSING`), run each `actionId` at most once, and keep an action log for at least 3 months.
* Call AVG only from its backend and check every verdict's signature, challenge id and `actionId` (`VERDICT_INVALID` otherwise).
* Enforce the owner's PolicyVC terms from the verdict, and count daily limits from its own transaction history (`POLICY_LIMIT_EXCEEDED`).
* Put the call amount, in the currency of the tool's amount settings, in Tier 3 and 4 challenges.

## **Legacy Flow (AVG 1.1.0, Deprecated)**

The old **AVG 1.1.0** flow, where the agent fetched the request from AVG and submitted its proof to AVG for an HMAC-signed result (`POST /v1/proof-requests`, `POST /v1/verification/request` and `/v1/presentation/...`), is **off by default**: those calls then answer `404`. The operator can switch it on for a while so that services already integrated keep working. It will be removed: build on `POST /v1/challenge` and `POST /v1/verify`.

## **Conventions**

* All traffic is HTTPS only (TLS 1.3 preferred, TLS 1.2 permitted).
* Request and response bodies are JSON (`Content-Type: application/json`). A body over 5 MB is refused with `413`.
* Timestamps are ISO 8601 in UTC; verdict times are seconds since 1970 (UTC).
* Read the HTTP status first and the `code` second. The `message` text is for people and can change. See [Standard Response Format](standard-response-format.md).
* `POST /v1/challenge` refuses a field it does not know (`400 INVALID_REQUEST`, `details.fields` names it). `POST /v1/verify` **ignores** a field that is not one of its four (`challengeId`, `presentation`, `proof`, `holderPublicKey`); it is not an error there.
* No call takes a service id or an `aud`. On a hosted AVG the API key identifies the service. See [Do I need the service id?](do-i-need-the-service-id.md).
