# Tier Mapping Guide

Every tool a service lists in the Zetrix Registry gets a risk tier. The tier decides which credentials and claims an agent must show, and how much the owner is involved. This guide helps you pick the right tier for each tool. The registry controller checks the tiers at approval, and Zetrix checks them again at the Zetrix Super Admin sign-off.

The tier follows what the action does to the owner's account, whatever the service type or industry.

## **The Rule**

| Tier | Name | What the tool does |
| --- | --- | --- |
| Tier 0 | Public view | Reads public data. No account needed. |
| Tier 1 | Account view | Reads the owner's own data. |
| Tier 2 | Account change | Changes data. No money moves and it can be undone. |
| Tier 3 | Transact | Moves money or makes a binding commitment, e.g. buy, pay, book. |
| Tier 4 | Irreversible | Money leaves or the action cannot be undone, e.g. withdraw. |
| Recovery | Owner only | Cancels or undoes an earlier action, or changes account security. Never for agents: the service denies these to agents. The owner uses them in the service's own app or portal. |

{% hint style="info" %}
A tool that can do more than one thing takes the tier of the riskiest thing it can do, or the service splits it. A tool that is not listed is denied by the service.
{% endhint %}

## **Examples by Industry**

| Industry (example) | Tier 0 | Tier 1 | Tier 2 | Tier 3 | Tier 4 | Recovery (owner only) |
| --- | --- | --- | --- | --- | --- | --- |
| Crypto exchange | Prices, order book | Balances, open orders | Price alert, watchlist | Place a buy or sell order | Withdraw to an outside wallet | Cancel order, freeze account |
| Bank | FX rates, branch finder | Balance, statements | Nickname a payee, alerts | Pay a saved biller, transfer to own account | Transfer to a new payee or to a third party | Add a new payee, change limits, lock card |
| E-commerce or marketplace | Search catalog, product details | Order status, past orders | Cart, wishlist, promo code | Checkout and pay | Non-refundable purchase (gift card, flash sale) | Cancel order, change delivery address after payment |
| Government services (road tax, fines) | Fee calculator, office hours | My fines, licence expiry | Save vehicle details, reminders | Pay a fine, renew road tax | Submit an application that cannot be withdrawn | Appeal or dispute, change registered address |
| Insurance | Plan comparison, quote | My policies, claim status | Contact preferences | Buy a policy, pay premium | Surrender a policy (cash out) | Cancel in the free-look period, change beneficiary |
| Utilities | Tariffs, outage map | Bills, usage history | Paperless billing, alerts | Pay a bill | (usually none) | Close the account |
| Healthcare or clinic | Clinics, doctors, hours | My appointments | Reschedule an appointment | Book a paid consult, pay a deposit | (usually none) | Share medical records with a new party |
| Zakat or charity | Rates, nisab calculator | Payment history | Save zakat profile | (see Tier 4) | Pay zakat or a donation (final, no refund) | Change the linked bank account |

## **What Each Tier Usually Asks For**

| Tier | Agent Cert | Identity VC and claims (examples) | Owner involvement |
| --- | --- | --- | --- |
| Tier 0 | Basic or Verified, as the service sets | None (no personal data) | Enabled only |
| Tier 1 | Verified | Often none, or agent name only | Enabled; consent for extra claims |
| Tier 2 | Verified | Maybe owner name to match the account | Same as Tier 1 |
| Tier 3 | Verified | Document number to link the agent to the customer; age check (not available yet) for age-limited goods | Starts not enabled. Once enabled, the agent acts on its own within the owner settings (e.g. amount and daily limits). |
| Tier 4 | Verified | As Tier 3, often a stricter ID issuer (e.g. MyDigital ID only) | Starts not enabled. Once enabled, the owner says yes on every call, within the owner settings, with a fresh challenge bound to the call amount and destination where the tool has them. |
| Recovery | Not for agents | None | The owner uses the service's own app or portal. |

**Tier 4 examples**

| Action | How it is bound |
| --- | --- |
| Withdraw or transfer | The owner says "withdraw RM200 to account 1234". The wallet checks RM200 against the owner settings (e.g. a withdrawal limit and a daily limit), shows the amount and account in chat and gets a yes. The service puts the call amount and destination in the challenge and the agent signs both, so they cannot be changed. |
| Pay a bill or buy crypto | As above. The destination is the biller account or wallet address. |
| Pay zakat or make a non-refundable purchase | Final, no refund. The call amount (and destination, if any) is signed as above. |
| Submit an application that cannot be withdrawn, or port a number out | No amount or destination. The challenge is bound to the actionId, and the owner still says yes in chat. |

## **Tricky Cases**

| Case | Tier |
| --- | --- |
| Booking a free slot | Tier 2. With a no-show fee it is Tier 3 (binding commitment). |
| Adding a new payee | Moves no money, but it is the usual first step in fraud. Recovery, not Tier 2. |
| Final payments (zakat, donations, non-refundable purchases) | Tier 4, even for small amounts. |
| Government submissions | Paying a fine is Tier 3. A legal declaration that cannot be withdrawn is Tier 4, even with no money. |
| Changing an address or contact | A display preference is Tier 2. If it reroutes deliveries, OTPs or payouts, it is Recovery. |
| Closing an account or changing contacts used for OTPs | Recovery, not Tier 4. |

## **By Service Type**

| | Tool or API | MCP Server | Agent Service (A2A) | Skill |
| --- | --- | --- | --- | --- |
| What counts as one tool | One operation (operationId), e.g. `POST /orders` | One MCP tool name, e.g. `PlaceOrder` | One skill on the A2A Agent Card | One fixed tool: `DownloadSkillPackage` |
| Where the tool list comes from | OpenAPI spec | `tools/list` | A2A Agent Card | Fixed by the Zetrix Registry Admin |
| Tier hints the service has | HTTP method (GET vs POST or DELETE). A weak hint only. | MCP annotations (`readOnlyHint`, `destructiveHint`). Hints only. | None | None |
| Call bound to the challenge | actionId on every protected call; Tier 4 also the call amount and destination, where the tool has them | actionId on every protected call; Tier 4 also the call amount and destination, where the tool has them | actionId on every protected call; a Tier 4 skill takes the amount and destination as its own inputs | Tier 1: actionId. Tier 0: no. The package is checked separately, by its hash in the Service Cert. |
| Watch out for | One endpoint doing several things (an action field): take the riskiest tier, or split it | All tools share one endpoint, so the tier comes from the tool name on the service card | A broad skill ("manage my portfolio") takes the tier of its riskiest action: split it | Tier 0 or Tier 1 only. Calls the skill makes are tiered by the called service, not by the skill. |

The service sets the tier. HTTP methods and MCP annotations are only hints.

## **Owner Settings by Industry (Examples)**

Examples of owner settings a service could list per tool. The service picks the settings; the owner fills the values in chat. Types are described on the [Registry and Service Cert](../registry/README.md#service-card) page.

| Industry (example) | Tier | Tool | Owner settings the service could offer (type) |
| --- | --- | --- | --- |
| Crypto exchange | 0 | GetOrderbooks | None: Enabled only |
| Crypto exchange | 1 | GetBalance | Coins the agent can see (pick many) |
| Crypto exchange | 2 | SetPriceAlert | Most alerts at one time (number) |
| Crypto exchange | 3 | PlaceOrder | Pairs it can trade (pick many: BTCMYR, ETHMYR); least per order (number, currency, MYR); most per order (number, currency, MYR); daily amount (number, currency, MYR) |
| Crypto exchange | 4 | Withdraw | Addresses it can send to (text list); most per withdrawal (number, currency, MYR); daily amount (number, currency, MYR) |
| Bank | 1 | ViewStatements | How many months back it can read (number) |
| Bank | 2 | SetAlerts | Alert types it can turn on (pick many: LOW_BALANCE, LARGE_DEBIT, LOGIN) |
| Bank | 3 | PayBiller | Billers it can pay (text list); most per payment (number, currency, MYR) |
| Bank | 4 | TransferToNewPayee | Most per transfer (number, currency, MYR); daily amount (number, currency, MYR); allowed until (date) |
| E-commerce or marketplace | 1 | ViewOrders | None: Enabled only |
| E-commerce or marketplace | 2 | UpdateCart | Most items in the cart (number) |
| E-commerce or marketplace | 3 | Checkout | Product categories (pick many); least per order (number, currency); most per order (number, currency); deliver only to (text list) |
| E-commerce or marketplace | 4 | BuyGiftCard | Most per purchase (number, currency); daily amount (number, currency) |
| Government services | 1 | ViewFines | Vehicle plates it can look up (text list) |
| Government services | 3 | PayFine | Vehicle plates (text list); most per payment (number, currency, MYR) |
| Government services | 3 | RenewRoadTax | Vehicle plates (text list); renewal period (pick one: 6M, 12M); most per renewal (number, currency, MYR) |
| Government services | 4 | SubmitApplication | Application types (pick many); send a copy to (text list, email); reference shown on the form (text) |
| Insurance | 1 | MyPolicies | None: Enabled only |
| Insurance | 3 | PayPremium | Policies it can pay for (text list); most per payment (number, currency) |
| Insurance | 4 | SurrenderPolicy | Policies it may surrender (text list); allowed until (date) |
| Utilities | 3 | PayBill | Account numbers (text list); most per bill (number, currency) |
| Healthcare or clinic | 2 | RescheduleAppointment | Weekdays only (yes or no) |
| Healthcare or clinic | 3 | BookPaidConsult | Clinics (pick many); most per booking (number, currency) |
| Zakat or charity | 4 | PayZakat | Zakat types (pick many: INCOME, SAVINGS, FITRAH); most per payment (number, currency, MYR); daily amount (number, currency, MYR) |

**Tips**

* Tier 0 tools have no owner settings: the owner only enables them. Recovery tools have none: they are for the owner only.
* Amounts, including daily amounts, are only on Tier 3 and 4 tools, with one currency per tool. The service counts daily amounts from its own transaction history.
* Once the owner enables a tool, every setting on it must be filled. Keep it to the 2 or 3 settings that matter.
* Pick one and pick many show the service's own codes (e.g. BTCMYR). Say what they mean in the setting description.
* A tool with no setting it needs (e.g. ViewOrders) is Enabled only.
