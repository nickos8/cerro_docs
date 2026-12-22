# 05. Data model

The main records in Cerro and how they connect. Source tags are explained in the [README](README.md#how-to-read-the-sources).

**How we know:** we recorded the field *names* in API responses, never the values. `[API]` The names below are what the API uses. The real database tables may differ: **GUESS (Q35)**.

## The picture

```mermaid
erDiagram
    CLIENT ||--o{ BOOKING : makes
    CLIENT ||--o{ CONSIGNEE : has
    BOOKING ||--|{ BOOKING_META : "has rows"
    CONSIGNEE ||--o{ BOOKING_META : receives
    BOOKING_META ||--|| BOOKING_TRN : "has one"
    BOOKING_TRN ||--o{ BOOKING_TRN_STATUS : "history"
    BOOKING_TRN ||--o{ VISIBILITY : "dates"
    BOOKING_META ||--o| HWB_SHIPPING : becomes
    HWB_SHIPPING ||--o{ HWB_META : "box sizes"
    HWB_SHIPPING ||--o| SHIPPING_CHARGE : "priced by"
    HWB_SHIPPING }o--o{ CARGO_TRANSFER : "travels on"
    HWB_SHIPPING ||--o{ DELIVERY_WAYBILL : "delivery tries"
    DELIVERY_RUN ||--|{ DELIVERY_WAYBILL : contains
```

Field names and links come from `[API]`. The line endings (one or many) are our reading of whether the API returned a list or a single record. "One HWB per booking row" is a **GUESS (Q35)**.

## The records

| Record | In plain words | Key fields |
|---|---|---|
| `client` | A customer | `account_number`, `name`, `credit_limit`, `payment_terms`, `account_status` |
| `consignee` | A receiver, saved under a client | `client_id`, `name`, `contact_no`, `address` |
| `booking` | One pickup request | `booking_no`, `client_id`, `pickup_date`, `pickup_address_id`, `booking_status` |
| `booking_meta` | One destination row in a booking | `booking_id`, `consignee_id`, `quantity`, `freight_mode`, `service_mode` |
| `booking_trn` | The transaction (TN) for that row | `booking_meta_id`, `transaction_no` |
| `booking_trn_status` | One line of its history | `status`, `reason`, `remarks`, `encoded_by`, `created_at` |
| `pickup_info` | The pickup for a TN | `pickup_no`, `service_provider`, `driver`, `helper`, `vehicle` |
| `hwb_shipping` | The House Waybill | `hwb_no`, `booking_meta_id`, `carrier_id`, `chargeable_weight`, `hwb_status` |
| `hwb_meta` | One set of box dimensions | `hwb_length`, `hwb_width`, `hwb_height`, `hwb_qty` |
| `shipping_charge` | All fees for an HWB | `rate_type`, `base_freight_rate`, `vat`, `grand_total`, `paid_amount` |
| `cargo_transfer` | A CTL | `cargo_transfer_no`, `service_partner`, `carrier`, `status` |
| `delivery_run` | A delivery list | `delivery_no`, `vehicle_id`, `attempts`, `status` |
| `delivery_waybill` | One HWB on one delivery list | `delivery_run_id`, `hwb_shipping_id`, `delivery_status` |
| `visibility` | Dates and approval | `etd`, `eta`, `atd`, `ata`, `target_delivery_at`, `approval_status` |

`[API]`

*Example: BK-0001 has two `booking_meta` rows, one for Cebu and one for Davao. Each has its own TN, and later its own HWB.*

## Four things that will help you

**1. `booking_meta` is the centre.** The TN and the HWB both point to it. `[API]` The name is vague; we read it as "one destination": **GUESS (Q35)**.

**2. Movement status is a history, not one field.** Each change adds a `booking_trn_status` row, and the newest one is the current status. `[API]` `[CODE: constants-ZrbcxwnU.js]` The billing stage is a single field, `hwb_status`.

**3. An HWB can probably be split over several transfers: GUESS (Q18).** The link between an HWB and a CTL holds its own `out_qty` and `uom`, and the HWB has a `remaining_qty`. `[API]`

*Example: HWB-0001 has 10 boxes. CTL-0001 takes 6 (`out_qty` 6), so `remaining_qty` is 4.*

**4. The same record can have different names.** `booking_transactions` in one response is `booking_trn` in another, and `client_id` sometimes holds a whole client instead of a number. `[API]` Check the response before you use a field.

## Patterns, in Laravel terms

| What we saw `[API]` | What it probably is |
|---|---|
| `tenant_id` on most records | Every query must stay inside one company |
| `deleted_at` | Soft deletes |
| `contactable_type` + `contactable_id`, `addressable_type` + `addressable_id` | Polymorphic relations: one contacts table shared by clients, users and others |
| `pivot` on roles and transfers | Many-to-many relations |
| `data`, `links`, `meta` in lists | Laravel's paginated API resources |

The right column is a **GUESS (Q35)** until we see the backend, but these are standard Laravel names.

## Not seen

SOA, payment, payable and disbursement records. Our accounts cannot open Finance.
