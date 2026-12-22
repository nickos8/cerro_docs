# Module 9: Finance, money coming in

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

> **Frontend code only.** Our accounts cannot open these screens, so nothing here was seen working. The order of steps is our reading of the code: **GUESS (Q30)**.

## Purpose
Charges the client for a shipment and records the payment. `[MENU]` `[CODE: files below]`

## Words you need
- **SOA:** Statement of Account, a bill that groups several HWBs. `[CODE: index-BeE8ziO0.js]`
- **EWT:** Expanded Withholding Tax, a part of the bill that the client pays to the government instead of to us. `[GENERAL]`
- **Journal entry:** an accounting record with matching debit and credit amounts. `[GENERAL]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Billing Engine | `/finance/billing-engine` | `index-BeE8ziO0.js` |
| Invoicing | `/finance/invoicing` | `index-BX5MZ1KQ.js` |
| Collections | `/finance/collections` | `index-C8wS348u.js` |
| Accounts Receivable | `/finance/account-receivables` | `index-Z5jByAWx.js` |

## The flow

```mermaid
flowchart TD
    A["HWB created<br/>Operations"] --> B["Billing Engine<br/>add charges"]
    B --> C{"Client credit limit<br/>above 0?"}
    C -- Yes --> D["Invoicing<br/>group HWBs into an SOA"]
    D --> E["Mark SOA as billed"]
    E --> F["Collections<br/>record payment"]
    C -- No --> F
    D -. return .-> B
    F -. return .-> B
```

The credit limit check and both "return" paths are in the code. `[CODE: index-BeE8ziO0.js, api-Dve_CP-m.js]`

*Example: ABC Trading has a credit limit, so HWB-0001 and HWB-0002 go on SOA-0001. Juan's Store has none, so its HWB goes straight to Collections.*

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Save charges as a draft | `apply-charges` | `PUT /api/hwbshippings/{hwb}/draft` |
| Submit charges | `apply-charges` | `POST /api/hwbshippings/{hwb}/billing-engine` |
| Create an SOA | `create-invoice` | `POST /api/soas` |
| Mark an SOA as billed | `bill-invoicing-soa` | `PUT /api/soas/{id}/bill` |
| Cancel an SOA | `cancel-invoicing-soa` | `PUT /api/soas/{id}/cancel` |
| Return an HWB from Invoicing | `return-invoicing-hwb-to-billing` | `PUT /api/invoicing/hwbshippings/{hwb}/revert` |
| Return an HWB from Collections | `return-collection-hwb-to-billing` | `PUT /api/collections/hwbshippings/{hwb}/revert` |
| Record a payment | `create-collection` | `POST /api/collection-payment` |
| Create a receivable entry | `create-ar-entry` | `POST api/account-receivables` |

`[CODE: files above, api-Dve_CP-m.js, create-DyS0nwKY.js]`

## How charges are priced
The Billing Engine describes about 20 pricing methods. `[CODE: index-BeE8ziO0.js]` They fall into a few families:

- **By weight:** chargeable weight × the rate of its bracket. Some have a flat minimum; some split the weight across brackets.
- **By distance:** the same ideas, using kilometres
- **By trip or route:** one flat rate, sometimes with extra for each additional trip
- **By time or service level:** a rate from the matching time bracket

*Example (made-up rates): 34.29 kg falls in the 21–50 kg bracket at ₱40 per kg. 34.29 × 40 = ₱1,371.60.*

## Business rules
- Base freight rate, declared value, weight and dimensions must all be above zero. `[CODE: index-BeE8ziO0.js]`
- Marking an SOA as billed cannot be undone, and asks who delivered and received it. `[CODE: index-BX5MZ1KQ.js]`
- Cancelling an SOA needs a reason and cannot be undone. `[CODE: index-BX5MZ1KQ.js]`
- Payment methods: cash, e-payment, cheque, credit card, debit card, bank deposit. `[CODE: index-C8wS348u.js]`
- The payment form handles VAT and withholding tax. `[CODE: index-C8wS348u.js]`

When a receivable entry is created, and by whom, is a **GUESS (Q31)**.

## Related modules
Before: [Shipping](02-shipping.md). See also [money going out](10-finance-money-out.md).
