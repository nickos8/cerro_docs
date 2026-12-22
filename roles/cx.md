# Role guide: Customer Experience (Cx)

Cerro role: `customer_experience_l3`. Source tags are explained in the [README](../README.md#how-to-read-the-sources).

**In one line:** Cx starts every scheduled shipment by creating the booking, and fixes it when plans change.

## Pages Cx can open

| Page | In the menu? | Use |
|---|:-:|---|
| Booking | Yes | Create and manage bookings |
| Clients | Not confirmed | Client records |
| Vendors | Not confirmed | Vendor records |
| Failed Pickup Updates | **No**, direct link only | Reschedule a failed pickup |

All other pages we tried sent Cx back to the dashboard. `[SCREEN: Cx, all pages]`

## Process 1: create a booking

**Where:** Shipment Management → Booking → Create Booking
**Before:** the client asks for a pickup.

1. Pick the client. Cards show whether it is a Credit or Cash account.
2. Check the pickup address and contact. Use "Change Address" or "Change Contact" if needed.
3. Add one row per destination: consignee, package types, quantity, freight mode, service mode.
4. Fill in the preferred pickup date and time, commodity class, commodity type and remarks.
5. Submit, then confirm.

`[SCREEN: Create Booking]` `[TUTORIAL: Booking]`

**After:** the booking is Open and its transactions are Initiated. **GUESS (Q1)**: we saw open bookings with Initiated transactions waiting for pickup, but did not create one. `[SCREEN: Create Pickup]`
**Next:** Fleet or Operations creates the pickup.

*Example: ABC Trading, 2 boxes to Juan's Store, Air, Door to Door, Friday 9:00 AM.*

## Process 2: reschedule or cancel a booking

**Where:** Booking

- **Reschedule:** choose a new pickup date and time, and a reason.
- **Cancel:** choose a reason and confirm.

`[CODE: index-B8FOsyJ5.js]` `[PERM]`

The page counts bookings by status: Open, Rescheduled, Ongoing, Cancelled, Closed, Pending. `[SCREEN: Booking]`

*Example: ABC Trading is closed on Friday, so Cx moves the pickup to Monday.*

## Process 3: reschedule a failed pickup

**Where:** `/freight-management/transport-execution/pickup-updater/failed`

1. Select the failed transaction. The card shows "Failed (1st attempt)".
2. Enter the new pickup date and time, the driver, an optional helper, the reason and remarks.
3. Submit.

`[SCREEN: Failed Pickup Updates]`

Cx has permission to assign a driver and helper, but not a vehicle. `[PERM]` The page is missing from its menu, so we don't know if Cx really does this job. **GUESS (Q6)**

## Process 4: keep client records up to date

**Where:** Data Management → Clients

- **Client Information:** name, contact details, business and organization type, addresses, tax registration
- **Other tabs:** Compliance Assurance, Consignees, Shipper's Contacts, Shipper's Addresses, Custom Rates

`[SCREEN: Client details]`

Cx can add clients and edit most of this. `[PERM]` It can also view vendor details, contacts, addresses, rates and vehicles. `[PERM]`

## What Cx cannot do

Create pickup manifests, receive cargo, create shipments, transfer, deliver, or open Visibility and Track and Trace. `[PERM]`

**Worth knowing:** if a client asks "where is my cargo?", this account cannot open the tracking page. **GUESS (Q17)**: we don't know if that is intended.
