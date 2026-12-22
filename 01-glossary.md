# 01. Glossary

Source tags are explained in the [README](README.md#how-to-read-the-sources). Entries tagged `[GENERAL]` are common logistics meanings, not something Cerro itself states.

## The people

- **Client:** the customer who books the shipment. `[SCREEN: Booking]`
- **Shipper:** the party sending the cargo. `[GENERAL]`
- **Consignee:** the party receiving the cargo. `[GENERAL]` In Cerro you pick one for each destination in a booking. `[TUTORIAL: Booking]`
- **Service provider:** whoever handles a pickup or delivery, with drivers and vehicles. `[TUTORIAL: Create Pickup]`
- **Service partner:** the partner handling a transfer; each has a station code. `[TUTORIAL: Cargo Transfer]`
- **Carrier:** the company that moves the cargo, such as an airline or shipping line. `[GENERAL]`
- **Helper:** a person who assists the driver. `[GENERAL]`
- **Commuter:** a registered driver or staff member who carries the cargo, chosen instead of a company vehicle. `[TUTORIAL: Delivery]`

**Example:** ABC Trading (client and shipper) sends 2 boxes to Juan's Store (consignee).

## The numbers and documents

- **Booking number:** identifies one booking. `[SCREEN: Booking]`
- **TN / TRN / Tracking No.:** the transaction number. A booking can hold several transactions, one per destination: **GUESS (Q35)**. `[CODE: index-DsG6Y6mb.js]` `[TUTORIAL: Create Pickup]`
- **HWB (House Waybill):** the shipment document created when a shipment is confirmed. `[TUTORIAL: Shipping]`
- **Manifest:** a list of the cargo on one trip. `[GENERAL]` Cerro has pickup, transfer and delivery manifests. `[TUTORIAL: Create Pickup, Cargo Transfer, Delivery]`
- **CTL (Cargo Transfer List):** the manifest for cargo moved between hubs or branches. `[TUTORIAL: Cargo Transfer]`
- **POD (Proof of Delivery):** a photo or PDF showing that the cargo arrived, 10 MB maximum. `[TUTORIAL: Delivery]`
- **SOA (Statement of Account):** a bill that can group HWBs for a client. `[CODE: index-BeE8ziO0.js]`

**Example:** Booking `BK-0001` has transaction `TN-0001`. When it ships it gets waybill `HWB-0001`, which later travels on `CTL-0001`. (Made-up formats.)

## How the cargo moves

- **Freight mode:** Air, Land or Sea. `[TUTORIAL: Booking]`
- **Service mode:** where the service starts and ends: Port to Port, Door to Door, Door to Port, Port to Door, or Point to Point. `[CODE: index-DsG6Y6mb.js]`
- **Service level:** how fast; the Spot form offers Regular and Express. `[CODE: direct-rTk4SWJK.js]`
- **Scheduled shipment:** a shipment created from a booking. `[TUTORIAL: Shipping]`
- **Spot (or Direct) shipment:** a walk-in or urgent shipment that skips the booking calendar. `[TUTORIAL: Spot Shipment]`
- **Origin / Destination:** where the cargo starts and ends, shown with IATA codes. `[CODE: constants-ZrbcxwnU.js]`
- **IATA code:** a short location code, such as `MNL` for Manila. `[GENERAL]`
- **Last mile (final mile):** the last trip to the consignee. `[TUTORIAL: Delivery]`
- **Inter-origin transfer:** moving waybills to another warehouse *before* the cargo transfer. `[CODE: index-Pb5sa85_.js]`

## Times

- **ETD / ETA:** estimated time of departure / arrival. `[CODE: index-BJHMnDoe.js]`
- **ATD / ATA:** actual time of departure / arrival. `[CODE: index-BJHMnDoe.js]`
- **Target delivery date:** the promised date; changes appear to need approval, **GUESS (Q8)**. `[SCREEN: Visibility]` `[PERM]`

## Weight

- **Actual weight:** what the scale says. `[GENERAL]`
- **Volumetric weight:** a weight worked out from the size of the cargo. `[GENERAL]`
- **CBM:** cubic metres, used for sea freight. `[GENERAL]`
- **Chargeable weight:** the figure used for pricing. `[CODE: index-BeE8ziO0.js]`

How the frontend works it out `[CODE: chargeable-weight-CDQCnQAr.js, index-Di_jnMEb.js]`:

| Mode | Size formula (cm) | Chargeable |
|---|---|---|
| Air, Land | L × W × H × packages ÷ 3,500 | The larger of actual and volumetric |
| Sea | L × W × H × packages ÷ 1,000,000 | The volume (CBM) |

If "Charged to Actual" is ticked, Air and Land use the actual weight. Sea uses the actual weight only when it is the larger number.

**Example:** 2 boxes of 50 × 40 × 30 cm weigh 20 kg in total and go by air. 50 × 40 × 30 × 2 ÷ 3,500 = 34.29. That is more than 20, so the chargeable weight is 34.29 kg.

## Payment

- **Payment term:** Prepaid, Collect, On Account Shipper, or On Account Consignee. `[CODE: direct-rTk4SWJK.js]`
- **Prepaid / Collect:** the sender pays first / the receiver pays on arrival. `[GENERAL]` Cerro's exact rules: **GUESS (Q10)**
- **AR / AP:** accounts receivable (money owed to us) / accounts payable (money we owe). `[GENERAL]`

## System words

- **Tenant:** one company using Cerro. `[SCREEN: Login]`
- **Module:** one area of the system, such as Booking. A platform admin can switch main areas off for a tenant. `[CODE: _tenantId-miEYxB0n.js]`
- **Permission:** a single allowed action, such as `book-client`. `[PERM]`
- **Feature flag:** a switch that turns a feature on or off without a new release. `[GENERAL]` Cerro checks flags, for example for maintenance mode. `[CODE: index-DsG6Y6mb.js]`
- **Athena:** Cerro's AI assistant. `[MENU]`
