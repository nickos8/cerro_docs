# Module 10: Finance, money going out

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

> **Frontend code only.** Our accounts cannot open these screens, so nothing here was seen working. The order of steps is our reading of the code: **GUESS (Q30)**.

## Purpose
Records what the company owes to vendors, approves it, and pays it by cheque. `[CODE: files below]`

## Words you need
- **AP (payable):** a bill we owe to a vendor. `[GENERAL]`
- **Disbursement:** a payment going out. One can cover several payables. `[CODE: index-Y-Pbim3u.js]`
- **PDC:** post-dated cheque, a cheque dated in the future. `[CODE: create-cUP7HBRa.js]`
- **Debit and credit:** the two sides of an accounting entry; they must match. `[GENERAL]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Accounts Payable dashboard | `/finance/account-payables` | `index-BMkuswKP.js` |
| New payable entry | `/finance/account-payables/create` | `create-cUP7HBRa.js` |
| Disbursements | `/finance/disbursement` | `index-Y-Pbim3u.js` |

## The flow

1. **Create** a payable for a vendor, with its invoice and accounting entries.
2. **Review:** approve it, reject it, or return it for editing.
3. **Pay:** create a disbursement covering one or more payables, and print the cheque.

*Example: a trucking vendor bills ₱5,000. Staff create AP-0001, a reviewer approves it, and a cheque is printed.*

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create a payable | `create-ap-entry` | `POST api/account-payable` |
| Approve | `approve-ap-entry` | `PATCH /api/account-payable/{id}/accept` |
| Reject | `reject-ap-entry` | `PATCH /api/account-payable/{id}/reject` |
| Return for editing | `return-ap-entry` | `PATCH /api/account-payable/{id}/return` |
| Create a disbursement | `create-disbursement` | `POST api/disbursements` |
| Cancel a disbursement | `cancel-disbursement` | `PATCH /api/disbursements/{id}/cancel` |

`[CODE: files above, api-Dve_CP-m.js]`

## Business rules
- Total debit must equal total credit, and neither can be zero. `[CODE: create-cUP7HBRa.js]`
- Transaction date, AP classification, net payable and an account are required. `[CODE: create-cUP7HBRa.js]`
- Cancelling a disbursement voids the cheque and makes its payables outstanding again. It cannot be undone. `[CODE: index-Y-Pbim3u.js]`
- Cheque layouts exist for BDO, China Bank and Security Bank. `[MENU]`

Whether one person can create, approve and pay the same bill is a **GUESS (Q32)**. The permissions are separate, so it depends on how roles are set up.

## Related modules
Vendors and accounts come from [Data Management](08-data-management.md).
