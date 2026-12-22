# Module 1: Booking

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Records a client's request to have cargo picked up. Every scheduled shipment starts here. `[TUTORIAL: Booking]`

## Users
Cx creates, reschedules and cancels. Fleet and Operations can only view. `[PERM]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Booking list and calendar | `/freight-management/booking` | `index-B8FOsyJ5.js` |
| Create booking | `/freight-management/booking/booking-credit-account` | `booking-credit-account-D7z2g_Zl.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create | `book-client` | `POST /api/bookings` |
| Reschedule | `reschedule-booking` | `PUT /api/bookings/{id}/reschedule` |
| Cancel | `cancel-booking` | `PUT /api/bookings/{id}/cancel` |

`[CODE: index-B8FOsyJ5.js, booking-credit-account-D7z2g_Zl.js]` `[PERM]`

## Data fields
`[SCREEN: Create Booking]`

- **Whole booking:** client, pickup address, contact, preferred pickup date and time, commodity class, commodity type, remarks
- **Each destination row:** consignee, package types, quantity, freight mode, service mode

Commodity classes: Cadaver, Dangerous Goods, General Cargo, Live Animals, Perishable. `[SCREEN: Create Shipment]`

## Statuses
Open, Rescheduled, Ongoing, Cancelled, Closed, Pending. `[SCREEN: Booking]`

These describe the **booking**. Each destination inside it has its own transaction status, starting at Initiated. `[SCREEN: Create Pickup]` What moves a booking from one status to the next is a **GUESS (Q20)**.

## Business rules
- One booking can have several destinations. "Apply Same Shipment Settings" copies the first row's settings to the others. `[TUTORIAL: Booking]`
- Rescheduling and cancelling both ask for a reason. `[CODE: index-B8FOsyJ5.js]`

*Example: BK-0001 has two rows: 2 boxes to Cebu by air, and 5 boxes to Davao by sea.*

## Related modules
Next: [Pickup](03-pickup.md). Client data comes from Data Management.
