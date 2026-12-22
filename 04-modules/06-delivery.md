# Module 6: Delivery

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Handles the last trip to the consignee and records the proof of delivery. `[TUTORIAL: Delivery]`

## Users
Fleet and Operations. `[PERM]`

## Screens

| Screen | Address, after `/freight-management/transport-execution` | Frontend file |
|---|---|---|
| HWB List, Delivery List Update (tabs) | `/delivery` | `index-Cn6XzvOw.js` |
| Cargo Delivery List | `/delivery/view-list` | `view-list-BIaCDu3z.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create a delivery list | `create-delivery-manifest` | `POST /api/delivery-run` |
| Update Cargo Status (one HWB, no list) | `update-delivery-cargo-status` | `POST /api/delivery-run/update` |
| Record results for a delivery list | `update-delivery-manifest` | `POST /api/delivery-run`, the same call as creating |

`[CODE: index-Cn6XzvOw.js]` `[PERM]`

## Data fields
`[SCREEN: Delivery]`

- **Delivery list:** service provider, vehicle type, plate number, van number (optional), drivers, helpers, remarks
- **Update Cargo Status:** Pickup at Port or Commuter, carrier, carrier reference, status, reason, date, time, remarks, proof
- **Delivery List Update:** delivery status, reason, remarks, proof

## Statuses and reasons
`[CODE: index-Cn6XzvOw.js]`

- **Delivery Successful:** Received By Consignee, Received by Authorized Representative. Picked Up versions of both also exist.
- **Failed Delivery:** consignee not available, asked to reschedule, unreachable, wrong or incomplete address, payment not ready, wrong item, weather or access, damaged, missing item, unmanifested item, vehicle issue, refused, returned to shipper

Cards also carry a label for how the cargo came in: In Transit/Vehicle, In Transit/Commuter, or Shipment Finalized.

## Business rules
- One delivery list can hold many waybills. Update Cargo Status takes one at a time. `[TUTORIAL: Delivery]`
- The proof is one image or PDF, 10 MB maximum, and the tutorial calls it optional. `[CODE: index-Cn6XzvOw.js]` `[TUTORIAL: Delivery]`
- Cards show the attempt number, such as "1st attempt". `[SCREEN: Delivery]` The Cargo Delivery List has columns for a first and second attempt. `[SCREEN: Cargo Delivery List]`

*Example: DM-0001 has 3 waybills. Two are delivered. The third is Failed Delivery, "Consignee Not Available".*

## Related modules
Before: [Transfer](05-transfer.md). Next: [Visibility](07-visibility.md) for POD Returned.
