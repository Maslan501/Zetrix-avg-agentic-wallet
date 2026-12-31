# Do I need the service id?

**No. You never send it.**

* **Which calls take it?** None. `POST /v1/challenge` and `POST /v1/verify` have no service id and no `aud` field. A hosted AVG knows who you are from your **API key** (`Authorization: Bearer <key>`). A Local AVG serves one service, so it needs nothing.
* **What is it for, then?** AVG puts it in every verdict it signs for you, as `aud` ("audience", who the verdict is for). Your backend only **compares** `aud` with the value it expects, so a verdict made for another service is refused.
* **Does `POST /v1/verify` need it?** No. The body is `challengeId`, `presentation`, `proof` and `holderPublicKey`. Any other field is ignored.
* **Where does `aud` come from?** Hosted AVG: your service id (`svc_...`). Local AVG: `service.name` in the Local AVG's config file.
* **How do I find my service id?** Ask your registry controller (the person who onboarded your service) or the AVG operator: the service id is in the service record of the Zetrix Registry Admin. The API Keys page does not show it, and no public AVG call returns it.
* **I do not have it. Can I still check the verdict?** Yes. Either
  1. compare `serviceDid` in the verdict with your own did:zid (it is the same value as `service.did` in the challenge you created), or
  2. make one call in UAT, verify the verdict, read `aud` from it, and keep that value in your settings.

Everything else in [How to Check the Verdict](signed-verification-result.md#how-to-check-the-verdict) stays: signature, `iss`, `exp`, `jti` / `challengeId`, `actionId`, `tier`.
