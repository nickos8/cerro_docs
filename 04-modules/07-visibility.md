# Module 7: Visibility

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Shows where every transaction is, and handles delivery dates and approvals. `[TUTORIAL: Visibility]`

## Users
Operations updates and approves. Fleet can view. Cx has no access. `[PERM]` `[SCREEN: Cx, all pages]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Visibility: Transaction Summary, For Approval (tabs) | `/visibility` | `index-BJHMnDoe.js` |
| Track and Trace | `/freight-management/visibility/track-trace` | `index-BjSEW6Zg.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Move the status forward | `update-visibility-status` | `POST /api/visibilities/{id}/update-shipment` |
| Bulk Update | `update-visibility-status` | `POST /api/visibilities/bulk-update-shipment` |
| Set Time Markers, Update Target Delivery Date | `update-visibility-status` | `POST /api/booking-trns/{id}/visibilities` |
| Review Target Delivery Date | `approve-target-delivery` | `POST /api/visibilities/{id}/approve` |

`[CODE: index-BJHMnDoe.js, api-Dve_CP-m.js]` `[PERM]`

## Data fields
- **Time markers:** ETD, ETA, ATD, ATA `[SCREEN: Visibility]`
- **Target delivery date:** new date, remarks `[SCREEN: Visibility]`
- **Review:** submitted by, submitted date, origin, destination, target date, manager remarks `[SCREEN: Visibility]`
- **Track and Trace:** shipment details, a timeline of every status, and documents such as the SOA, HWB and proof of delivery `[SCREEN: Track and Trace]` `[CODE: index-BjSEW6Zg.js]`

## Statuses
- **You cannot choose the next status freely.** Only two moves exist here: In-Transit → Received at Destination, and Delivery Successful → POD Returned. `[CODE: index-BJHMnDoe.js]`
- **Performance:** On-Time or Late `[CODE: index-BJHMnDoe.js]`
- **Approval:** Pending, Approved, Rejected `[CODE: index-BJHMnDoe.js]`

## Business rules
- All four time markers are required together, including the *actual* times. `[CODE: index-DsG6Y6mb.js]` This suggests you cannot save only the estimates before departure: **GUESS (Q26)**
- The review window has "Save and Approve" and "Go Back". We saw no Reject button, although a Rejected status exists. **GUESS (Q27)** `[SCREEN: Visibility]`
- Bulk Update skips shipments that are not in one of the two starting statuses. `[CODE: index-BJHMnDoe.js]`

*Example: HWB-0001 lands in Cebu. Operations moves it from In-Transit to Received at Destination.*

## Related modules
Uses data from every module before it. Closest: [Transfer](05-transfer.md) and [Delivery](06-delivery.md).
