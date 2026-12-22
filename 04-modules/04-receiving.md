# Module 4: Receiving

Also called Acceptance in the page address and tutorial.

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Records cargo arriving at the warehouse, brought by a driver or delivered directly. `[SCREEN: Receiving]`

## Users
Fleet and Operations. `[PERM]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Receiving | `/freight-management/transport-execution/acceptance` | `index-CxOhMNcR.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Accept, single update | `update-receiving-cargo-status` | `POST api/accept-to-warehouse` |
| Accept, bulk update | `update-receiving-cargo-status` | `POST api/acceptance` |

`[CODE: index-CxOhMNcR.js]` `[PERM]`

## Data fields
Actual date accepted, actual time accepted, inbound reason, remarks. `[SCREEN: Receiving]` `[TUTORIAL: Receiving]`

- **Bulk update:** one reason and remarks for every selected transaction
- **Single update:** a separate reason and remarks for each

## Statuses
Lists: Accepted by courier. After accepting: Accepted to warehouse. `[CODE: index-CxOhMNcR.js]`

## Business rules
- Every selected transaction needs a reason, remarks, date and time before you can accept. Remarks have a default based on the reason. `[TUTORIAL: Receiving]`
- If the reason or date is still empty when saving, the code sends "Accepted" and today's date. `[CODE: index-CxOhMNcR.js]`
- The date picker is set to block past days, as in Pickup. **GUESS (Q23)** `[CODE: index-CxOhMNcR.js]`

*Example: a van returns with cargo for 6 transactions. Fleet selects all 6, uses Bulk update, and accepts them once.*

## Related modules
Before: [Pickup](03-pickup.md). Next: [Shipping](02-shipping.md).
