# 03. Main flow: one shipment from booking to delivery

We follow a made-up shipment: ABC Trading sends 2 boxes from Manila to Juan's Store in Cebu, by air, door to door.

We did not save any form, so nobody has watched these statuses change yet. The status **names** come from the code. Where the **trigger** is not stated by the code or a tutorial, it is marked GUESS.

## The picture

```mermaid
flowchart TD
    A["1. Booking<br/>Cx"] --> B["2. Create pickup<br/>Fleet or Operations"]
    B --> C{"3. Picked up?"}
    C -- Yes --> D["4. Receiving at warehouse<br/>Fleet or Operations"]
    C -- No --> R["Reschedule pickup"]
    R --> C
    D --> E["5. Create shipment and HWB<br/>Operations"]
    E --> F["6. Cargo transfer<br/>Operations creates, Fleet can update"]
    F --> G["7. Received at destination<br/>Operations"]
    G --> H["8. Delivery<br/>Fleet or Operations"]
    H --> I{"Delivered?"}
    I -- Yes --> J["9. POD returned<br/>Operations"]
    I -- No --> K["Failed delivery"]
    K -. "GUESS Q4" .-> H
    E -. "timing: GUESS Q2" .-> L["10. Billing<br/>Finance"]
```

The order is confirmed by the timeline of a finished shipment. `[SCREEN: Track and Trace]` It showed: Initiated → For Pickup First Attempt → Accepted By Courier → Accepted To Warehouse → Ready For Shipment → CTL Created → CTL In-Progress → In-Transit → Delivery Attempt → received. We did not see "Received at Destination" on that one, so step 7 may not always happen. **GUESS (Q4)**

## Status changes

GUESS here means we know the status and its place in the order, but have not confirmed which action sets it.

| # | Action | Status after | Who has the permission | Trigger |
|---|---|---|---|---|
| 1 | Create booking | Initiated | Cx | GUESS (Q1) |
| 2 | Create pickup | For pickup first attempt | Fleet, Operations | GUESS (Q1) |
| 3a | Accept pickup | Accepted by courier | Cx, Fleet, Operations | GUESS (Q1) |
| 3b | Mark pickup failed | Failed | Cx, Fleet, Operations | GUESS (Q1) |
| 3c | Reschedule failed pickup | For pickup second attempt | Cx, Fleet, Operations | GUESS (Q1) |
| 4 | Accept at warehouse | Accepted to warehouse | Fleet, Operations | Confirmed `[CODE: index-CxOhMNcR.js]` |
| 5 | Confirm shipment | Ready for shipment | Operations | GUESS (Q1) |
| 6a | Create transfer | CTL created | Operations | GUESS (Q1) |
| 6b | Save carrier details | CTL In-Progress | Fleet, Operations | Confirmed `[TUTORIAL: Cargo Transfer List]` |
| 6c | Finalize transfer | In-Transit | Fleet, Operations | GUESS (Q1) |
| 7 | Update visibility | Received at Destination | Operations | Confirmed `[CODE: index-BJHMnDoe.js]` |
| 8a | Create delivery list | Delivery attempt | Fleet, Operations | GUESS (Q1) |
| 8b | Record the result | Delivery Successful or Failed Delivery | Fleet, Operations | Confirmed `[CODE: index-Cn6XzvOw.js]` |
| 9 | Update visibility | POD Returned | Operations | Confirmed `[CODE: index-BJHMnDoe.js]` |

"Who" comes from `[PERM]`. "Confirmed" means the frontend says so; the server side is unseen.

**Billing is a separate track.** An HWB has a movement status (this table) and a billing stage at the same time. See [Shipping](04-modules/02-shipping.md#statuses-one-hwb-two-tracks).

## Step by step

### 1. Booking
Shipment Management → Booking → Create Booking. Cx picks the client, consignee, package type, quantity, freight mode, service mode, pickup date and time, and commodity. `[TUTORIAL: Booking]`

*Example: 2 boxes, Air, Door to Door, pickup Friday 9:00 AM.*

### 2. Create pickup
Transport Management → Pickup → Create Pickup. Choose an open booking and one or more destinations, then a service provider, driver and vehicle. This generates a pickup manifest. `[TUTORIAL: Create Pickup]`

### 3. Update pickup
In the Update Pickup tab, the pickup is accepted or marked as failed. The page works on first and second attempts. Failed ones are handled in "Manage Missed Pickup". `[CODE: list-MZ65ov_e.js, index-BazJjknj.js]`

### 4. Receiving
Transport Management → Receiving. It lists cargo with the status "accepted by courier". Staff enter the date, time and inbound reason, for one shipment or many. `[CODE: index-CxOhMNcR.js]` `[TUTORIAL: Receiving]`

### 5. Create the shipment
Shipment Management → Shipping. Operations enters the measured weight, size, carrier and payment term. Confirming it generates the HWB. `[TUTORIAL: Shipping]`

The screen shows "accepted to warehouse" transactions as active, and those still in pickup as pending. `[CODE: index-Di_jnMEb.js]`

*Example: the boxes weigh 20 kg but measure as 34.29 kg, so 34.29 kg is chargeable. See the [glossary](01-glossary.md#weight).*

### 6. Cargo transfer
Transport Management → Transfer. `[TUTORIAL: Cargo Transfer, Cargo Transfer List]`

1. Select waybills and a carrier, then submit. This creates the CTL.
2. Open the CTL and save its carrier details. It moves to In Progress.
3. Choose who provides the service: in-house (vehicle or commuter) or a third party. Then finalize.

### 7. Received at destination
On the Visibility screen, the next status is chosen for you: In-Transit becomes Received at Destination. `[CODE: index-BJHMnDoe.js]`

### 8. Delivery
Transport Management → Delivery. `[TUTORIAL: Delivery]`

1. Group waybills into a delivery list with a driver and vehicle.
2. Record the result: who received it, date, time, and an optional proof image.

For "Pickup at Port" or a commuter, "Update Cargo Status" records the result for one waybill directly, instead of creating a delivery list.

A failed delivery needs a reason, such as "Consignee Not Available". The form has fields for a rescheduled date and time. `[CODE: index-Cn6XzvOw.js]`

### 9. POD returned
On Visibility, Delivery Successful becomes POD Returned. `[CODE: index-BJHMnDoe.js]`

### 10. Billing (short version)
In the Billing Engine, charges are added and submitted. Where the HWB goes next depends on the client's credit limit `[CODE: index-BeE8ziO0.js]`:

- **Above 0:** Invoicing, to be put on an SOA.
- **0 or empty:** Collection, for payment.

The full finance steps are in [Finance, money coming in](04-modules/09-finance-money-in.md).

## Shortcuts and undo

- **Spot shipment:** skips the booking calendar, for walk-in or urgent cargo. `[TUTORIAL: Spot Shipment]` The spot shipment we looked at still had the pickup and warehouse statuses in its timeline. `[SCREEN: Track and Trace]` Whether staff do those steps or Cerro fills them in is a **GUESS (Q9)**.
- **Cancel waybill:** permanently voids everything from the booking to the HWB. It is refused if a finalized transfer has already left. `[CODE: constants-ZrbcxwnU.js]`
- **Update waybill:** the name is misleading. It *deletes* the HWB and sends the transaction back to the shipping list. `[CODE: constants-ZrbcxwnU.js]`

*Example: the wrong carrier was chosen on HWB-0001. "Update waybill" lets you create the shipment again; "Cancel waybill" would end the whole transaction.*

For each role's full steps, see the guides: [Cx](roles/cx.md), [Fleet](roles/fleet.md), [Operations](roles/operations.md). For fields and rules, see the module files listed in the [README](README.md#reading-order).

## Check yourself

1. Which role creates the booking, and which creates the HWB?
2. What must happen before cargo shows up in Receiving?
3. What decides whether an HWB goes to Invoicing or Collection?
