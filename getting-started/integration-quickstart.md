# Service Integration Quickstart

This page lists what a service (website, API, agent or MCP server) must do to verify calling agents through AVG.

{% hint style="info" %}
Services do not log in to the Zetrix Registry Admin in Phase 1. Your registry controller onboards your service and hands you the API key.
{% endhint %}

## **Before You Integrate**

Give your registry controller the following so they can submit your onboarding application:

| Item                    | Notes                                                                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Service details         | Name, type, description, endpoint URL (HTTPS), version.                                                                                                   |
| Company details         | Company name, registration number, country, technical contact.                                                                                            |
| Domain proof            | Add the DNS TXT record the portal generates: name `_zetrix-verify.<endpoint domain>`, value `zetrix-verify=<token>`. Keep it while the service is active. |
| Required credential     | `Basic only`, `Verified only`, or `Basic or Verified`.                                                                                                    |
| Allowed claims          | Extra (identity) claims you need beyond the defaults, with a written justification for personal claims.                                                   |
| Callback URL            | HTTPS, on the verified endpoint domain. A hosted AVG sends no callback in the current flow.                                                               |
| OpenAgenet listing data | Capability tags, use case examples, input / output description, manifest / schema link, OpenAgenet domains.                                               |
| Supporting documents    | At least one (e.g. company registration certificate). PDF, JPG or PNG, up to 5 MB each, maximum 15 files.                                                 |

After approval you receive, **once**:

| Credential | Use |
| --- | --- |
| API key | Authenticates your backend's calls to AVG. |
| Service id (`svc_...`) | The `aud` of every verdict AVG signs for you. |

You also need a **proof endpoint** of your own: the address where the agent posts its answer to your challenge.

## **Integration Steps**

1. **Receive the agent's call.** When an agent calls a tool and you need to know who it is, decide the tool's risk tier (0 to 4).
2. **Create a challenge.** From your backend, call `POST /v1/challenge` (see **Challenge** under [API Specification](../api-specification/README.md)) with your API key as a bearer token and the `tier`. For Tier 1 to 4 include the wallet's `actionId` for this call; for Tier 3 and 4 the `amount`; for Tier 4 the `destination`.
3. **Send the challenge to the agent unchanged,** with the address of your proof endpoint, in the `PROOF-REQUEST` header of an x401 `401` answer. Do not change a byte: the agent signs a hash of it.
4. **Receive the agent's answer** at your proof endpoint: its presentation (VP), its proof of key possession (`proof`) and its `holderPublicKey`.
5. **Verify through AVG.** Call `POST /v1/verify` (see **Verification**) with the `challengeId` and what the agent sent. AVG answers with the signed verdict in the same call.
6. **Check the verdict** with AVG's keys at `GET /.well-known/jwks.json`: the ES256 signature, `iss`, `aud` (your service id), `exp`, `jti` and `challengeId`, `actionId` and `tier`. Only then read `decision`. See [Signed Verdict](../api-specification/signed-verification-result.md).
7. **Decide.** On ALLOW, apply the owner's `policyTerms` (Tier 1 to 4) to the call. A verdict proves identity and the owner's settings; serving the call is your decision.

## **Checklist**

* [ ] API key stored in a secret manager, on the backend only: never in an agent, a browser, a log or source code.
* [ ] A new challenge for every agent call, and a fresh one for every Tier 4 call. Each works once and expires after 5 minutes.
* [ ] The challenge passed to the agent byte for byte.
* [ ] Every verdict checked against the JWKS keys (re-fetched for an unknown `kid`), with `iss`, `aud`, `exp`, `jti`, `challengeId`, `actionId` and `tier`, and used once.
* [ ] Requests only claims within the tier's ceiling and your approved claims.
* [ ] Handles `RATE_LIMITED` (60 challenges and 60 verifications a minute, counted separately) using the `Retry-After` header.
* [ ] **Fails closed:** no verdict (`503`, `500` or any error) means no pass. On `503 VERIFIER_UNAVAILABLE` sends the same verify call again after `Retry-After`.
