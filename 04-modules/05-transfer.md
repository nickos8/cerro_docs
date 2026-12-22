# Module 5: Transfer

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Moves waybills between hubs or branches, from the origin warehouse towards the destination. `[TUTORIAL: Cargo Transfer]`

## Users
Operations creates transfers. Fleet and Operations update and finalize them. `[PERM]`

## Screens

| Screen | Address, after `/freight-management/transport-execution` | Frontend file |
|---|---|---|
| Create Cargo Transfer | `/transfer` | `index-2Fn460f_.js` |
| Cargo Transfer List | `/transfer/cargo-transfer-list` | `cargo-transfer-list-DhgYNRHA.js` |
| Inter-origin Transfer | `/transfer/inter-origin`, not available to our accounts | `index-Pb5sa85_.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create a CTL | `create-cargo-transfer` | `POST /api/cargo-transfer` |
| Save changes | `update-cargo-transfer` | `PUT api/cargo-transfer/{id}` |
| Finalize | `update-cargo-transfer` | `PUT`, then `PATCH api/cargo-transfer/{id}/finalize` |
| Remove a waybill | `update-cargo-transfer` | `DELETE api/cargo-transfer/{id}/waybill/{id}` |

`[CODE: files above]` The list page checks no separate permission for finalizing or removing. `[CODE: cargo-transfer-list-DhgYNRHA.js]`

## Data fields
`[SCREEN: Transfer, Cargo Transfer List]`

- **Carrier details:** service partner, station code, service carrier, carrier reference number, remarks
- **Each waybill:** remaining quantity, out quantity, unit of measure (UOM)
- **In-house by vehicle:** vehicle type, plate number, van number, drivers, helpers
- **In-house by commuter:** personnel, position, contact number
- **Third party:** company, contact, vehicle, driver, helper

## Statuses
Created → In Progress → In-Transit, once finalized. `[SCREEN: Cargo Transfer List]` `[TUTORIAL: Cargo Transfer List]` We saw all three on the list; that finalizing sets In-Transit is a **GUESS (Q1)**.

## Business rules
`[CODE: index-2Fn460f_.js]` unless shown otherwise.

- All waybills in one transfer must have the same service partner.
- Service partner, carrier and carrier reference number are required, and every waybill needs a UOM.
- A vehicle needs at least one driver with a contact number. `[CODE: cargo-transfer-list-DhgYNRHA.js]`
- Finalizing also saves your latest changes first. `[CODE: cargo-transfer-list-DhgYNRHA.js]`

*Example: CTL-0001 carries HWB-0001 and HWB-0002, both for the same partner. HWB-0003 has a different partner, so it needs its own CTL.*

## Related modules
Before: [Shipping](02-shipping.md). Next: [Visibility](07-visibility.md) for arrival, then [Delivery](06-delivery.md).
