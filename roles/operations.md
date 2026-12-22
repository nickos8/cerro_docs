# Role guide: Operations (Custodian and Supervisor)

Cerro role: `operations_l2_supervisor`. The Custodian and Supervisor accounts share it, with the same 76 permissions and the same pages, so this guide covers both. `[PERM]` `[SCREEN: Operations, all pages]`

Source tags are explained in the [README](../README.md#how-to-read-the-sources).

**In one line:** Operations turns received cargo into a shipment, moves it between hubs, and approves changes.

Operations can do everything in the [Fleet guide](fleet.md). `[PERM]` This page covers only what is extra.

## Extra pages

Operations dashboard, Shipping, Reports, Vendors, Carriers. `[SCREEN: Operations, all pages]`

## Process 1: create the shipment and HWB

**Where:** Shipment Management → Shipping
**Before:** Accepted to warehouse. Transactions still in pickup are listed as pending. `[CODE: index-Di_jnMEb.js]`

1. Pick the client to see its pending bookings, then the transaction.
2. Check the freight mode, service level, carrier, payment term and date shipped.
3. Enter the declared value, actual weight, size and number of packages. Chargeable weight is calculated for you.
4. Review the charges, then confirm.

`[TUTORIAL: Shipping]` `[CODE: index-Di_jnMEb.js]` We opened the first step of the form for a new shipment, not for a booked one. `[SCREEN: Create Shipment]`

**After:** an HWB is created, with the status Ready for shipment. **GUESS (Q1)**

**Rules**
- An HWB number that is already in use is rejected. `[CODE: index-Di_jnMEb.js]`
- If the charges fail to save, the shipment is still created. Add the charges in the Billing Engine. `[CODE: index-Di_jnMEb.js]`

*Example: 2 boxes, 20 kg, 34.29 kg chargeable, becomes HWB-0001.*

## Process 2: create a Spot shipment

For walk-in or urgent cargo. The screen says you can "start a new shipment for them directly" with the client's Create Shipment button. `[SCREEN: Shipping]`

The separate Spot page now redirects to the main Shipping page, because a feature flag merges the two. The tutorial still describes the old page. `[CODE: direct-rTk4SWJK.js]`

## Process 3: manage waybills

**Where:** Shipping → House Waybill List. Tabs: For costing, Charges applied, Cancelled, Unlisted. `[SCREEN: House Waybill List]`

| Action | What it really does |
|---|---|
| Print label, View PDF | Prints the QR label or the waybill |
| Update Waybill | **Deletes** the HWB and returns the transaction to the shipping list |
| Cancel Waybill | **Permanently voids** everything from the booking to the HWB; needs a reason |

Cancelling is refused if a finalized cargo transfer has already left. `[CODE: constants-ZrbcxwnU.js]`

## Process 4: create a cargo transfer

**Where:** Transport Management → Transfer

1. Select one or more waybills. Each shows its remaining quantity.
2. Choose the service partner and carrier, and enter the carrier's reference number. The station code fills itself in.
3. Set the quantity going out for each waybill. You can bundle waybills under one unit of measure.
4. Submit.

`[SCREEN: Transfer]` `[TUTORIAL: Cargo Transfer]`

**After:** CTL created. **GUESS (Q1)** Saving and finalizing it is [Process 4 in the Fleet guide](fleet.md#process-4-update-a-cargo-transfer).

*Example: 2 boxes remain on HWB-0001. Sending 1 now should leave 1 for a later CTL.* **GUESS (Q18)**

## Process 5: keep tracking up to date

**Where:** Visibility. The Actions menu on a shipment offers: `[SCREEN: Visibility]`

- **Set Time Markers:** estimated and actual departure and arrival times
- **Update Target Delivery Date:** a new date and remarks
- **View Journey:** the shipment's history

Operations also moves the status forward, one shipment at a time or with Bulk Update: `[CODE: index-BJHMnDoe.js]`

- In-Transit → Received at Destination
- Delivery Successful → POD Returned

## Process 6: approve target delivery dates

**Where:** Visibility → For Approval → Actions → Review Target Delivery Date `[SCREEN: Visibility]`

Check the details, add manager remarks, then choose Save and Approve. We saw no Reject button. **GUESS (Q27)** `[SCREEN: Visibility]`

Whether the person who asked for the change can approve it themselves is unknown. **GUESS (Q8)**

## Process 7: watch performance

- **Operations dashboard:** shipment volume, delayed deliveries, failed pickups and deliveries, top routes and hubs. `[SCREEN: Operations dashboard]`
- **Reports:** Shipment Masterlist, Booking Summary, Top Clients By Shipment, Dispatch List. `[SCREEN: Reports]`

## Process 8: maintain records

- **Carriers:** add, edit, deactivate. `[SCREEN: Carriers]`
- **Clients:** add and update details. `[PERM]`
- **Vendors:** view details, contacts, addresses, rates and vehicles. `[PERM]`

## What Operations cannot do

Create, reschedule or cancel a whole booking (that is Cx), or open Finance and Inter-origin Transfer. `[PERM]`
