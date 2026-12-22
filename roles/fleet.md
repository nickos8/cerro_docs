# Role guide: Fleet Coordinator

Cerro role: `fleet_l2_supervisor`. Source tags are explained in the [README](../README.md#how-to-read-the-sources).

**In one line:** Fleet arranges drivers and vehicles, and records what happens at pickup, warehouse and delivery.

## Pages Fleet can open

Booking (view), Pickup, Pickup Manifest List, Failed Pickup Updates, Receiving, Transfer, Cargo Transfer List, Delivery, Cargo Delivery List, Visibility, Track and Trace, Clients (list). `[SCREEN: Fleet, all pages]`

Shipping, Reports, Vendors, Carriers and the Operations dashboard sent Fleet back to its dashboard. `[SCREEN: Fleet, all pages]`

## Process 1: create a pickup

**Where:** Transport Management → Pickup → Create Pickup
**Before:** an open booking has Initiated transactions.

1. Select the booking, then one or more destinations (transactions).
2. Choose the service provider, driver, optional helper, vehicle type and plate number.
3. Submit. This generates a pickup manifest.

`[SCREEN: Create Pickup]` `[TUTORIAL: Create Pickup]`

**After:** For pickup first attempt. **GUESS (Q1)**

The Pickup Manifest List can print, export, edit the quantity or details, and cancel transactions. `[SCREEN: Pickup Manifest List]`

*Example: driver Pedro and van ABC-123 are assigned to collect ABC Trading's 2 boxes.*

## Process 2: record the pickup result

**Where:** Pickup → Update Pickup
**Before:** the transaction shows "1st attempt" or "2nd attempt".

- **Picked up:** choose Accept Pickup, then enter the actual date, time and remarks. After: Accepted by courier. **GUESS (Q1)**
- **Not picked up:** enter the failure reason and remarks. After: Failed. **GUESS (Q1)**

`[SCREEN: Update Pickup]`

Failed pickups move to Manage Missed Pickup, where they get a new date, driver and reason. `[SCREEN: Failed Pickup Updates]`

## Process 3: receive cargo at the warehouse

**Where:** Transport Management → Receiving
**Before:** Accepted by courier. `[CODE: index-CxOhMNcR.js]`

1. Select one or more transactions.
2. Choose Single or Bulk update.
3. Enter the date, time, inbound reason and remarks, then accept.

`[SCREEN: Receiving]` `[TUTORIAL: Receiving]`

**After:** Accepted to warehouse. `[CODE: index-CxOhMNcR.js]`
**Next:** Operations creates the shipment. Fleet cannot do this step.

## Process 4: update a cargo transfer

**Where:** Transfer → Cargo Transfer List
**Before:** Operations has created the CTL.

1. **Carrier Details tab:** check the service partner, station code, carrier, reference number and quantities. Save. The CTL moves to In Progress.
2. **Service Provider tab:** choose In-house (vehicle or commuter) or Third party, and fill in the details.
3. Finalize.

`[SCREEN: Cargo Transfer List]` `[TUTORIAL: Cargo Transfer List]`

**After:** In-Transit. **GUESS (Q1)**

## Process 5: deliver

**Where:** Transport Management → Delivery

**Usual route, with a delivery list:**
1. In HWB List, select one or more waybills.
2. Choose the provider, vehicle, driver and optional helper, then submit.
3. After the trip, open Delivery List Update and record each waybill as Delivery Successful or Failed Delivery, with a reason.

**Direct route, one waybill at a time:**
1. Switch to "Update Cargo Status".
2. Choose Pickup at Port or Commuter.
3. Enter the reason, date, time and an optional proof image.

`[SCREEN: Delivery]` `[TUTORIAL: Delivery]` `[CODE: index-Cn6XzvOw.js]`

*Example: Juan receives the boxes at 2:00 PM. Fleet records Delivery Successful, "Received By Consignee", and adds a photo.*

## What Fleet can only look at

- **Bookings:** no Create Booking button. `[SCREEN: Booking]`
- **Visibility:** Fleet can view shipments and the For Approval tab. The Actions and Bulk Update buttons are visible, but Actions did not open when we clicked it. `[SCREEN: Visibility]` Fleet lacks the permissions to update a status or approve a date. `[PERM]`

## What Fleet cannot do

Create bookings, create shipments or waybills, create a new cargo transfer, change a visibility status, or approve target delivery dates. `[PERM]`
