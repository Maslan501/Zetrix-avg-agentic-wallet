---
hidden: true
---

# API Keys

The API key is how a hosted AVG knows which service is calling. It must be replaceable without downtime and blockable in an emergency. There is no signing secret: AVG signs each verdict with its own key. A service on a Local AVG has no Zetrix API key; the tab shows "Not used: this service runs a Local AVG".

The key page shows the keys only. It does not show the service id; the service id is in the service record, and a service does not need it to call AVG.

## **Who**

Approver and Client Admin for their own company's services. Super Admin for any service.

## **Key List**

Shows key ID, prefix and last 4 characters, status (`Active` / `Expiring` / `Revoked`), created date, created by and last used time.

## **Actions**

| Action | Effect |
| --- | --- |
| Rotate key | Creates a new key (shown once) and sets the old key to `Expiring`. The expiring key works for 24 hours, then is revoked automatically. |
| Revoke key | Stops the key at once; AVG rejects it within 60 seconds. Reason mandatory. |

## **Rules**

| Rule | Detail |
| --- | --- |
| Maximum keys | 2 non-revoked keys per service. |
| Last key | Revoking the only active key shows a warning that the service will stop working until a new key is created; revoked only after confirmation. |
| Storage | Only a hash of the key is stored. Full key never logged or shown again. |
| No fresh 2FA | Rotating or revoking does not ask for an extra authenticator code. |

## **Field Validation**

| Field | Description | Min | Max | Mandatory |
| --- | --- | --- | --- | --- |
| Action | Rotate / Revoke. | — | — | Yes |
| Revocation Reason | Mandatory for Revoke. No emojis. | 10 | 500 | No |
| Key ID / Prefix / Status / Last Used | Read-only. | — | — | Yes |

## **Messages**

| Situation | Message |
| --- | --- |
| Maximum keys reached | "Revoke the expiring key before rotating again." |

**Sequence Diagram**

<figure><img src="../.gitbook/assets/avg-06-api-keys-secret.svg" alt="Manage service API keys"><figcaption><p>Manage service API keys</p></figcaption></figure>
