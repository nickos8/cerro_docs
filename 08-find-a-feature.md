# 08. Find a feature

Look up what you want to do, then go to the page or the code.

- **Address:** add it after `https://proto.cerrov5.wyred.tech`
- **File:** the built file under `/assets/`, read on 2026-12-22. These names change with each release. The address stays more stable, so search the real source code by address first.

Source for the tables: `[MENU]` and `[CODE: index-DsG6Y6mb.js]`.

## Shipment work

| I want to… | Address | File | Read |
|---|---|---|---|
| See or reschedule bookings | `/freight-management/booking` | `index-B8FOsyJ5.js` | [Booking](04-modules/01-booking.md) |
| Create a booking | `/freight-management/booking/booking-credit-account` | `booking-credit-account-D7z2g_Zl.js` | [Booking](04-modules/01-booking.md) |
| Create a shipment or HWB | `/freight-management/shipping` | `index-Di_jnMEb.js` | [Shipping](04-modules/02-shipping.md) |
| Create or update a pickup | `/freight-management/transport-execution/pickup` | `index-BazJjknj.js` | [Pickup](04-modules/03-pickup.md) |
| See pickup manifests | `/freight-management/transport-execution/pickup/viewlist` | `viewlist-d0uYKda3.js` | [Pickup](04-modules/03-pickup.md) |
| Reschedule a failed pickup | `/freight-management/transport-execution/pickup-updater/failed` | `failed-D1p5Inh-.js` | [Pickup](04-modules/03-pickup.md) |
| Accept cargo at the warehouse | `/freight-management/transport-execution/acceptance` | `index-CxOhMNcR.js` | [Receiving](04-modules/04-receiving.md) |
| Create a cargo transfer | `/freight-management/transport-execution/transfer` | `index-2Fn460f_.js` | [Transfer](04-modules/05-transfer.md) |
| Finalize a cargo transfer | `/freight-management/transport-execution/transfer/cargo-transfer-list` | `cargo-transfer-list-DhgYNRHA.js` | [Transfer](04-modules/05-transfer.md) |
| Deliver, or record a result | `/freight-management/transport-execution/delivery` | `index-Cn6XzvOw.js` | [Delivery](04-modules/06-delivery.md) |
| See all deliveries | `/freight-management/transport-execution/delivery/view-list` | `view-list-BIaCDu3z.js` | [Delivery](04-modules/06-delivery.md) |
| Update a status or approve a date | `/visibility` | `index-BJHMnDoe.js` | [Visibility](04-modules/07-visibility.md) |
| Track one shipment | `/freight-management/visibility/track-trace` | `index-BjSEW6Zg.js` | [Visibility](04-modules/07-visibility.md) |

For `/visibility`, the page file `index-Xf6enScr.js` is only a small wrapper. The table lists the file with the real screen code.

## Money

| I want to… | Address | File | Read |
|---|---|---|---|
| Add charges to an HWB | `/finance/billing-engine` | `index-BeE8ziO0.js` | [Money in](04-modules/09-finance-money-in.md) |
| Create an SOA | `/finance/invoicing` | `index-BX5MZ1KQ.js` | [Money in](04-modules/09-finance-money-in.md) |
| Record a payment | `/finance/collections` | `index-C8wS348u.js` | [Money in](04-modules/09-finance-money-in.md) |
| Enter a vendor's bill | `/finance/account-payables/create` | `create-cUP7HBRa.js` | [Money out](04-modules/10-finance-money-out.md) |
| Pay a vendor | `/finance/disbursement` | `index-Y-Pbim3u.js` | [Money out](04-modules/10-finance-money-out.md) |
| Run a finance report | `/finance/reports` | `index-G2YzB6_e.js` | [Reports](04-modules/11-dashboards-reports.md) |

## Records and setup

| I want to… | Address | File | Read |
|---|---|---|---|
| Edit clients | `/master-data-management/client-data` | `index-Iau1-tFL.js` | [Data](04-modules/08-data-management.md) |
| Edit vendors | `/master-data-management/vendor-data` | `index-DXTCehug.js` | [Data](04-modules/08-data-management.md) |
| Edit carriers | `/master-data-management/carrier-masterlist` | `index-CubWFSn-.js` | [Data](04-modules/08-data-management.md) |
| Edit vehicles | `/master-data-management/vehicles` | `index-BnW_btnW.js` | [Data](04-modules/08-data-management.md) |
| Manage users | `/master-data-management/user-data` | `index-DWtxATmu.js` | [Admin](04-modules/12-admin-settings.md) |
| Manage roles | `/master-data-management/roles` | `index-B93nE_1W.js` | [Admin](04-modules/12-admin-settings.md) |
| Check who changed an HWB | `/admin/hwb-audit-trail` | `hwb-audit-trail-Ds_vyy3R.js` | [Admin](04-modules/12-admin-settings.md) |
| Run a shipment report | `/freight-management/reports` | `index-Bc76ijvL.js` | [Reports](04-modules/11-dashboards-reports.md) |

## Shared code

| Looking for… | File |
|---|---|
| Page list, permissions, login, status colours | `index-DsG6Y6mb.js` |
| Most API calls | `api-Dve_CP-m.js` |
| House Waybill List, HWB status names | `constants-ZrbcxwnU.js` |
| Chargeable weight formula | `chargeable-weight-CDQCnQAr.js` |
| Client form, vendor form | `clientForm-CVF-kaAe.js`, `vendorForm-Ctihv0yp.js` |
| Built-in tutorials | `route-V31fb52N.js` |

## Trace a feature yourself

*Example: what happens when you accept cargo?*

1. Find the page in the table: `/freight-management/transport-execution/acceptance`.
2. Open the page, press `F12`, and choose the **Network** tab.
3. Do the action **with test data only**, and look for the request it sends.
4. Here it is `POST api/accept-to-warehouse`. In Laravel, search `routes/api.php` for `accept-to-warehouse` to find its controller.

Step 4 assumes the backend is standard Laravel: **GUESS (Q36)**.
