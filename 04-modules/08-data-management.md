# Module 8: Data Management

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

## Purpose
Holds the lists that every other module picks from, such as clients, carriers and vehicles. `[MENU]`

*Example: Pickup offers a plate number only because someone added that vehicle here first.*

## Users
Which lists each role can open: `[PERM]` `[SCREEN: all roles, all pages]`

| List | Cx | Fleet | Operations |
|---|:-:|:-:|:-:|
| Clients | Edit | List only | Edit |
| Vendors | View | – | View |
| Carriers | – | – | Edit |

None of our accounts can open the other lists, so those come from code only.

## The lists

| List | What it is for | Used by | Frontend file |
|---|---|---|---|
| Clients | Customers and their addresses, contacts, consignees, custom rates | Booking, Shipping, Billing | `clientForm-CVF-kaAe.js` |
| Vendors | Suppliers, with contacts, addresses, rates, vehicles | Transfer, Accounts Payable | `vendorForm-Ctihv0yp.js` |
| Contracts | Agreements with clients and vendors, with expiry tracking | | `index-D6II5FsL.js` |
| Commodities | Types of goods and their compliance type | Booking | `index-DFWMHT1i.js` |
| Carriers | Air, land and sea carriers | Shipping, Transfer | `index-CubWFSn-.js` |
| Vehicles | Company vehicles, shown as plate numbers | Pickup, Delivery | `index-BnW_btnW.js` |
| Service Providers | Fleets that drivers and trips are assigned to | Pickup, Transfer, Delivery | `index-CWAc0jzn.js` |
| Service Partners | Partner stations that receive transfers | Transfer | `index-CkwSd4-8.js` |
| Stations | Station codes given to users and partners | Users, Service Partners | `index-Cr8oqWC3.js` |
| Departments | Departments that roles belong to | Roles | `index-DtuP_Vpm.js` |
| Chart of Accounts | Accounts used on payables | Finance | `index-ViZLaHHF.js` |

`[CODE: files above]` The menu also has Vehicle Types and Vehicle Services. `[MENU]`

**Easy to mix up:** a service *provider* is the fleet that does a trip. A service *partner* is the station that receives a transfer.

## Clients in detail

**Fields** `[SCREEN: Add Client]`: name, trade name, email, phone, business type, organization type, office and billing address, website, tax number, VAT status, registration file.

**Tabs on an existing client** `[SCREEN: Client details]`: Compliance Assurance, Consignees, Shipper's Contacts, Shipper's Addresses, Custom Rates.

**Statuses** `[CODE: clientForm-CVF-kaAe.js]`: Approved, Active, Under Review, Unsuccessful, Delinquent, Dormant, Freeze/Suspended, Offboarded.

**Credit limit matters:** a client with a credit limit above zero is billed through Invoicing. The others go to Collection. `[CODE: index-BeE8ziO0.js]`

## Business rules
- Carriers: name is required; code is a separate field. Carriers are deactivated, not deleted. `[SCREEN: Add Carrier, Carriers]`
- Accounts: deactivate one instead of deleting it. `[CODE: index-ViZLaHHF.js]`
- Renaming a service provider keeps the records already assigned to it. `[CODE: index-CWAc0jzn.js]`
- Importing accounts from Excel leaves existing codes unchanged. `[CODE: index-ViZLaHHF.js]`

## Main calls
`POST /api/carriers`, `PUT /api/carriers/{id}`, `POST /api/vehicles`, `POST /api/service-provider`, `POST /api/service-partners`, `POST /api/stations`, `POST /api/departments`, `POST /api/chart-of-accounts/import`. `[CODE: api-Dve_CP-m.js]`

## Related modules
Feeds [Booking](01-booking.md), [Pickup](03-pickup.md), [Transfer](05-transfer.md) and Finance.
