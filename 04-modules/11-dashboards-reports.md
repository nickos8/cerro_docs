# Module 11: Dashboards and Reports

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Dashboards show trends on screen. Reports list records you can export to Excel. `[SCREEN: Operations dashboard, Reports]`

## Dashboards
Each one needs its own permission. `[CODE: dashboard-tabs-7-Ot5Oj4.js]` Our Operations accounts can open only Operations; the others are from code.

| Dashboard | Address | Permission |
|---|---|---|
| Executive | `/dashboard/executive` | `view-executive-dashboard` |
| Business Performance | `/dashboard/business-performance` | `view-business-performance` |
| Operations | `/dashboard/ops` | `view-ops-dashboard` |
| Sales | `/dashboard/sales` | `view-bd-dashboard` |
| Sales Churn | `/dashboard/sales-churn` | `view-bd-sales-churn-dashboard` |
| Customer Experience | `/dashboard/cx` | `view-cx-dashboard` |
| Finance | `/dashboard/finance` | `view-fin-dashboard` |

- **Operations** shows on-time rate, failed pickups and deliveries, delays, top routes and hubs. `[SCREEN: Operations dashboard]` `[CODE: transport-operation-Dr3Wlhpf.js]`
- **Customer Experience** shows delivery performance, repeat customers, cancellations and proof-of-delivery completion. `[CODE: customer-experience-X3kKbBHA.js]` Our Cx account does not have this permission. `[PERM]`
- **Sales** shows revenue, volume and new clients. `[CODE: sales-performance-CJEJht1y.js]`

*Example: failed pickups jump this week. Operations sees it on the dashboard, then opens the Dispatch List report to find which drivers were involved.*

## Shipment reports
`/freight-management/reports`, for Operations. `[SCREEN: Reports]`

| Code | Report | Use it to |
|---|---|---|
| FM-0001 | Shipment Masterlist | See every date and status of each shipment in one row |
| FM-0002 | Booking Summary | Count bookings by status, freight mode and service mode |
| FM-0003 | Top Clients By Shipment | Rank clients by shipments and weight |
| FM-0004 | Dispatch List | List pickups, transfers and deliveries with drivers and vehicles |

**Tip for learning:** the Shipment Masterlist has a column for almost every step in the [main flow](../03-main-flow.md), from booking to POD returned. One row shows a shipment's whole life. `[SCREEN: Reports]`

## Finance reports
`/finance/reports`, from code only. `[CODE: index-G2YzB6_e.js]`

| Code | Report |
|---|---|
| FR-0001 | Shipment Ledger |
| FR-0002 | Rejected Payables List |
| FR-0003 | Cancelled Disbursements Report |
| FR-0004 | Cancelled SOA Report |
| FR-0005 | Waybill Charge Adjustment Report |

## Related modules
Reads from all shipment and finance modules.
