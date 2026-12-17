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
| Tool list               | Every tool with its endpoint path, description, risk tier (0 to 4 or Recovery) and owner settings. See [Tier Mapping Guide](tier-mapping-guide.md).          |
| Tier settings           | Per tier: accepted Agent Cert, accepted ID issuers, identity requirement (ID types, issuing countries), claim ceiling, age check (not available yet). Identity claims need a written justification. |
| Verified endpoints      | Every endpoint URL agents call, on the domain that passes the DNS check. Your proof endpoint must be on this domain too.                                    |
| AVG hosting             | Hosted AVG (run by Zetrix) or Local AVG (run in your own network).                                                                                         |
| Callback URL            | Not used in the current flow: the verdict comes back in the `POST /v1/verify` answer. (Callbacks belong to the legacy AVG 1.1.0 flow.)                       |
| Service public key      | Optional.                                                                                                                                                  |
| OpenAgenet listing data | Optional. Capability tags, use case examples, input / output description, manifest / schema link, OpenAgenet domains.                                     |
| Supporting documents    | At least one (e.g. company registration certificate). PDF, JPG or PNG, up to 5 MB each, maximum 15 files.                                                 |

After approval you receive, **once**:

| Credential | Use |
| --- | --- |
| API key | Authenticates your backend's calls to a hosted AVG. Not used with a Local AVG. |
| Service id (`svc_...`) | The `aud` of every verdict AVG signs for you. |

You also need a **proof endpoint** of your own: the HTTPS address, on your verified domain, where the agent posts its answer to your challenge. Zetrix provides an integration spec, a service SDK and a sandbox to test against.

## **Integration Steps**

1. **Receive the agent's call.** Refuse a tool that is not on your list (`TOOL_NOT_LISTED`), any Recovery tool, and a call with no `X401-ACTION-ID` header (`ACTION_ID_MISSING`). If the call carries a valid proof token, run it (step 8). Otherwise take the tool's risk tier (0 to 4).
2. **Create a challenge.** From your backend, call `POST /v1/challenge` (see **Challenge** under [API Specification](../api-specification/README.md)) with your API key as a bearer token and the `tier`. For Tier 1 to 4 include the wallet's `actionId` for this call; for Tier 3 and 4 the `amount`; for Tier 4 the `destination`.
3. **Answer `401` with the proof request** in the `PROOF-REQUEST` header: `{x401Version, challenge, proofEndpoint}`, with the challenge nested exactly as AVG returned it (see **x401 Headers** in [API Specification](../api-specification/README.md)). Do not change the challenge: the agent signs a hash of it.
4. **Receive the agent's answer** at your proof endpoint: its presentation (VP), its proof of key possession, its `holderPublicKey` and the challenge id.
5. **Verify through AVG.** Call `POST /v1/verify` (see **Verification**) with the `challengeId` and what the agent sent. AVG answers with the signed verdict in the same call.
6. **Check the verdict** with AVG's keys at `GET /.well-known/jwks.json`: the ES256 signature, `iss`, `aud` (your service id), `exp`, `jti` and `challengeId`, `actionId` and `tier`. Only then read `decision`. See [Signed Verdict](../api-specification/signed-verification-result.md).
7. **Decide.** On ALLOW, apply the owner's `policyTerms` (Tier 1 to 4) and your daily limits (`POLICY_LIMIT_EXCEEDED`), then return a **proof token** and when it expires. On DENY, refuse with the reason.
8. **Run the call** when the agent calls again with the `PROOF-RESPONSE` header (`{x401Version, challengeId, proofToken}`). Check your own token (Tier 0: reusable until it expires; Tier 1 to 4: single use, 2 minutes, for the same `actionId`, tool, amount and destination), run each `actionId` at most once, and keep an action log for at least 3 months.

## **Checklist**

* [ ] API key stored in a secret manager, on the backend only: never in an agent, a browser, a log or source code.
* [ ] A new challenge for every agent call, and a fresh one for every Tier 4 call. Each works once and expires after 5 minutes.
* [ ] The challenge passed to the agent byte for byte.
* [ ] Every verdict checked against the JWKS keys (re-fetched for an unknown `kid`), with `iss`, `aud`, `exp`, `jti`, `challengeId`, `actionId` and `tier`, and used once.
* [ ] Requests only claims within the tier's ceiling and your approved claims.
* [ ] Denies unlisted tools and Recovery tools; refuses calls with no `actionId`; runs each `actionId` once; keeps an action log for at least 3 months.
* [ ] Proof tokens checked on every call (`PROOF_TOKEN_INVALID` otherwise).
* [ ] Owner settings from `policyTerms` enforced, and daily limits counted per agent and per calendar day from your own transaction history.
* [ ] Tier 3 and 4 challenges carry the call amount in the tool's currency; Tier 4 the destination.
* [ ] Handles `RATE_LIMITED` (60 challenges and 60 verifications a minute, counted separately) using the `Retry-After` header.
* [ ] **Fails closed:** no verdict (`503`, `500` or any error) means no pass. On `503 VERIFIER_UNAVAILABLE` sends the same verify call again after `Retry-After`.
