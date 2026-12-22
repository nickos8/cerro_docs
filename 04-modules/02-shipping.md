# Module 2: Shipping and House Waybill

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Turns received cargo into an official shipment: confirms the real weight, sets the charges and creates the House Waybill (HWB). `[TUTORIAL: Shipping]`

## Users
Operations only. `[PERM]`

## Screens

| Screen | Address | Frontend file |
|---|---|---|
| Shipping | `/freight-management/shipping` | `index-Di_jnMEb.js` |
| House Waybill List | opens on top of the Shipping page | `constants-ZrbcxwnU.js` |
| Old Spot page | `/freight-management/shipping/direct`, now redirects to Shipping | `direct-rTk4SWJK.js` |

## Main actions

| Action | Permission | Frontend calls |
|---|---|---|
| Create from a booking | Not found (Q7) | `POST /api/shipping` |
| Create a Spot shipment | Not found (Q7) | `POST /api/shipping/direct` |
| Update Waybill (deletes the HWB) | `update-waybill` | `POST /api/shipping/{hwb}/update-waybill` |
| Cancel Waybill (voids everything) | `cancel-waybill` | `POST /api/shipping/{hwb}/cancel` |
| Print | `print-hwb`, `print-qr-code` | |

`[CODE: index-Di_jnMEb.js, api-Dve_CP-m.js]` `[PERM]`

## The form has four steps
`[SCREEN: Create Shipment]` We opened the first step. Fields in the later steps also come from `[CODE: index-Di_jnMEb.js]`.

1. **Shipment Details:** consignee, freight mode, date shipped, service mode, service level, carrier, commodity, payment term, HWB number
2. **Cargo & Measurements:** declared value, actual weight, length, width, height, number of packages, "Charged to Actual"
3. **Charges:** pick Custom, Standard or Spot rates, then adjust each fee and VAT
4. **Review & Submit**

Charge groups: transport, documents, pickup and delivery, packing, terminal and port, additional fees.

## Statuses: one HWB, two tracks

This is easy to mix up. An HWB carries two statuses at the same time. `[CODE: constants-ZrbcxwnU.js]`

| Track | Question it answers | Values |
|---|---|---|
| Movement | Where is the cargo? | Ready for shipment, CTL created, CTL In-Progress, In-Transit, Received at Destination, Delivery attempt, Delivery Successful, POD Returned |
| HWB stage | Where is it in billing? | Ready for shipment, Ready for collection, Ready for invoicing, Delivery Successful |

In the House Waybill List, the tab "For costing" shows HWBs at the stage *Ready for shipment*, and "Charges applied" shows *Ready for collection*. `[CODE: constants-ZrbcxwnU.js]`

*Example: HWB-0001 can be In-Transit (movement) and Ready for collection (stage) together.*

## Business rules
- An HWB number that already exists is rejected. Leaving it blank is allowed. `[CODE: index-Di_jnMEb.js]` `[TUTORIAL: Shipping]`
- At least one set of dimensions is needed, and chargeable weight must be above zero. `[CODE: index-Di_jnMEb.js]`
- Changing the freight mode clears the chosen rate. `[CODE: index-Di_jnMEb.js]`
- An HWB at Ready for collection offers Cancel Waybill but not Update Waybill. `[SCREEN: House Waybill List]`
- Cancelling is refused once a finalized transfer has left. `[CODE: constants-ZrbcxwnU.js]`
- Weight formulas are in the [glossary](../01-glossary.md#weight).

## Related modules
Before: [Receiving](04-receiving.md). Next: [Transfer](05-transfer.md), and billing in Finance.
