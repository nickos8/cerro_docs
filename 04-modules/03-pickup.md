# Module 3: Pickup

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Sends a driver to collect the cargo, then records whether it was collected. `[TUTORIAL: Create Pickup]`

## Users
Fleet and Operations do both parts. Cx holds the permissions for the result and for rescheduling, but cannot open the main Pickup page. `[PERM]` `[SCREEN: Cx, all pages]`

## Screens

| Screen | Address, after `/freight-management/transport-execution` | Frontend file |
|---|---|---|
| Create Pickup, Update Pickup (tabs) | `/pickup` | `index-BazJjknj.js`, `list-MZ65ov_e.js` |
| Pickup Manifest List | `/pickup/viewlist` | `viewlist-d0uYKda3.js` |
| Failed Pickup Updates | `/pickup-updater/failed` | `failed-D1p5Inh-.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create pickup | `create-pickup-manifest` | `POST api/bookings/pickup-info-bulk` |
| Accept pickup | `accept-pickup` | `POST api/pickup-updater/accept` |
| Mark as failed | `failed-pickup` | `POST api/pickup-updater/failed` |
| Reschedule a failed pickup | `reschedule-pickup` | `POST api/pickup-updater/reschedule` |
| Edit driver or vehicle | `edit-pickup-details` | `PUT /api/pickup-info/{id}` |
| Cancel one transaction | `cancel-booking-trn` | `DELETE /api/booking-trns/{id}/cancel` |
| Cancel several | `cancel-booking-trn` | `DELETE /api/booking-trns/bulk-cancel` |

`[CODE: files above, api-Dve_CP-m.js]` `[PERM]`

## Data fields
- **Create:** service provider, driver, contact number, helper (optional), vehicle type, plate number, van number `[SCREEN: Create Pickup]`
- **Accept:** actual pickup date and time, remarks `[SCREEN: Update Pickup]`
- **Fail:** failure reason, failure remarks `[SCREEN: Update Pickup]`
- **Reschedule:** new date and time, driver, helper, van number, reason, remarks `[SCREEN: Failed Pickup Updates]`

## Statuses
`[CODE: viewlist-d0uYKda3.js]` The screen builds these labels from the transaction's history:

- For pickup (1st attempt), then Failed (1st attempt)
- For pickup (2nd attempt), then Failed (2nd attempt)

We found no third attempt in the code. What happens after a second failure is a **GUESS (Q21)**.

## Business rules
- Editing pickup details needs a service provider, driver and vehicle. For an outside vendor, it needs the vendor, driver name and plate number. `[CODE: viewlist-d0uYKda3.js]`
- Quantity must be above zero, and changing it needs remarks. `[CODE: viewlist-d0uYKda3.js]`
- The date picker for the actual pickup date is set to block past days. `[CODE: list-MZ65ov_e.js]` So yesterday's pickup may not be recordable today: **GUESS (Q23)**

*Example: the shop was closed, so TN-0001 becomes Failed (1st attempt). It is rescheduled for Monday and shows as For pickup (2nd attempt).*

## Related modules
Before: [Booking](01-booking.md). Next: [Receiving](04-receiving.md).
