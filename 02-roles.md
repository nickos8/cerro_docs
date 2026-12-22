# 02. Roles

We logged in with four dummy accounts. Two of them, Custodian and Supervisor, have the **same** Cerro role, so there are three different roles here.

| Account label | Role name in Cerro | Permissions |
|---|---|---|
| Cx | `customer_experience_l3` | 38 |
| Fleet Coordinator | `fleet_l2_supervisor` | 33 |
| Custodian | `operations_l2_supervisor` | 76 |
| Supervisor | `operations_l2_supervisor` | 76 |

Step-by-step guides: [Cx](roles/cx.md), [Fleet](roles/fleet.md), [Operations](roles/operations.md).

Source for this page: `[PERM]`, unless another tag is shown. "Cannot" means the permission is missing from the account's list. We did not test whether the server also blocks it.

## How access works

A role holds permissions, and each permission belongs to a module group. The frontend uses the groups to decide which pages open. If you lack the group, it sends you back to the dashboard. This check only runs while the feature flag `rbac_module_scripts_feat` is on. `[CODE: index-DsG6Y6mb.js]`

**Example:** Fleet has no permission in the `shipping` group, so the Shipping page is missing from its menu. `[SCREEN: Fleet menu]`

## Module access

| Module group | Cx | Fleet | Operations |
|---|:-:|:-:|:-:|
| Booking | ✅ | ✅ | ✅ |
| Pickup status update | ✅ | ✅ | ✅ |
| Pickup manifest | – | ✅ | ✅ |
| Cargo receiving | – | ✅ | ✅ |
| Cargo transfer | – | ✅ | ✅ |
| Cargo delivery | – | ✅ | ✅ |
| Visibility | – | ✅ | ✅ |
| Shipping | – | – | ✅ |
| Operations dashboard | – | – | ✅ |
| Shipment reports | – | – | ✅ |
| Clients | ✅ | ✅ | ✅ |
| Vendors | ✅ | – | ✅ |
| Carriers | – | – | ✅ |

None of these roles has Finance or Inter-origin Transfer. Opening the Inter-origin Transfer page sent Fleet and Operations back to their dashboard. `[SCREEN: Inter-origin Transfer]`

## Customer Experience (Cx)

**Job:** talks to the client and creates the booking. (The job description is a **GUESS (Q6)**; the permissions are confirmed.)

- **Sees:** Shipment Management → Booking, and Data Management. `[SCREEN: Cx menu]`
- **Can:** create, reschedule, cancel and print bookings; add clients, contacts, addresses and consignees; view vendors.
- **Also holds:** accept pickup, mark pickup as failed, reschedule pickup, assign driver and helper. The Transport menu is not shown to Cx, but the Failed Pickup Updates page opens by direct link. `[SCREEN: Failed Pickup Updates]` Whether Cx is meant to use it is a **GUESS (Q6)**.
- **Cannot:** create pickup manifests, receive cargo, create shipments, transfer or deliver.

**Example:** ABC Trading calls to move its pickup to Friday. Cx reschedules the booking.

## Fleet (`fleet_l2_supervisor`)

**Job:** arranges vehicles and drivers, and handles the physical movement. (**GUESS (Q6)**)

- **Sees:** Booking, Transport Management, Visibility, Clients. `[SCREEN: Fleet menu]`
- **Can:** create pickup manifests, assign drivers and vehicles, accept or fail pickups, receive cargo, update transfers, create delivery lists, record delivery results. It can also cancel a single transaction inside a booking.
- **Can view only:** the list of bookings, clients, and the visibility approval list.
- **Cannot:** create bookings, create shipments or waybills, create a new cargo transfer, change a visibility status, or approve a target delivery date.

**Example:** Fleet assigns a driver and van to collect 2 boxes from ABC Trading.

## Operations (`operations_l2_supervisor`)

**Job:** runs the shipment from pickup to delivery and approves changes. (**GUESS (Q6)**)

- **Sees:** everything Fleet sees, plus the Operations dashboard, Shipping, Reports, Vendors and Carriers. `[SCREEN: Operations menu]`
- **Can, beyond Fleet:** create cargo transfers, cancel or update waybills, print waybills and QR codes, change visibility statuses, approve target delivery dates, manage carriers, view shipment reports.
- **Cannot:** create, reschedule or cancel a whole booking. Like Fleet, it can cancel a single transaction inside one.

**Example:** after 2 boxes are weighed, Operations confirms the shipment and prints its waybill.

## Things to notice

- Custodian and Supervisor are equal in Cerro, although the names suggest a supervisor should have more. **GUESS (Q5)**: we don't know if this is intended.
- The Shipping page has no "create shipment" permission in the lists we saw. Access to the page may be enough. **GUESS (Q7)**
- `l2` and `l3` in the role names match the role levels 1 to 3 in Cerro. `[CODE: index-B93nE_1W.js]` What each level may do is a **GUESS (Q6)**.

## Roles we have not seen

Finance, admin and driver accounts. The code also names a `super-admin` role and a separate platform admin login. `[CODE: index-DsG6Y6mb.js]`
