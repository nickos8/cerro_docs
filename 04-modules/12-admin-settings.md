# Module 12: Admin, Settings and Athena

Source tags are explained in the [README](../README.md#how-to-read-the-sources). API paths are what the frontend calls; the backend is unseen.

> **Frontend code only.** Our accounts cannot open these pages. Company Settings and Athena both showed a 403 (not allowed) page. `[SCREEN: 403]`

## Purpose
Controls who can use Cerro, how documents look, and how to correct wrong records.

## Two kinds of admin
- **Super-admin:** runs one company. Only this role can open Users and Roles. `[CODE: index-DsG6Y6mb.js]`
- **Platform admin:** runs all companies, with a separate login at `/platform-admin/login`. `[MENU]`

*Example: a new office worker needs an account, so the company's super-admin adds it. A new company joins Cerro, so the platform admin adds a tenant.*

## Screens

| Screen | What it does | Frontend file |
|---|---|---|
| Users | Add users, set status, change passwords, turn a user into a driver | `index-DWtxATmu.js` |
| Roles | Create roles and choose permissions; restore earlier versions | `index-B93nE_1W.js` |
| Drivers | Driver profile, licence and allowed vehicles | `index-E8qw-nsK.js` |
| Client Reassignment | Move shipments to a different client | `index-CXqNUEh7.js` |
| HWB Audit Trail | Show everything that happened to one HWB | `hwb-audit-trail-Ds_vyy3R.js` |
| Duplicate HWB Audit | Find and correct HWBs that share a number | `duplicate-hwb-audit-CkWpKxQE.js` |
| Sales Target Entries | Monthly targets per person or company | `sales-target-entries-kNBDh3Nz.js` |
| Document Branding | Logo, colour and company details on PDFs | `branding-COx2IrHh.js` |
| Accounting Rules | Which accounts each finance form uses | `accounting-rules-BoheLfwl.js` |
| Tenants (platform admin) | Add companies and switch their modules on or off | `index-Cm8Ep8jF.js`, `_tenantId-miEYxB0n.js` |

`[CODE: files above]`

## Statuses
- **Users:** Active, Dormant, Inactive `[CODE: index-DWtxATmu.js]`
- **Role levels:** Level 1, Level 2, Level 3 `[CODE: index-B93nE_1W.js]`
- **Tenants:** Trial, Active, Suspended `[CODE: index-Cm8Ep8jF.js]`

## Business rules
- Roles keep a history. Restoring an old version saves the current one first. `[CODE: index-B93nE_1W.js]`
- A waybill that shares its booking with other waybills cannot be moved to another client. `[CODE: index-CXqNUEh7.js]`
- Changing a client does not move the rest of the shipment's records, so the tool shows the impact first. `[CODE: index-CXqNUEh7.js]`
- Switching off a module hides it for the whole company, including super-admins. `[CODE: _tenantId-miEYxB0n.js]`

**Good to know when coding:** HWB numbers are meant to be unique, but the Duplicate HWB Audit exists because duplicates have happened. Many screens send a `record_id` along with the HWB number for this reason: **GUESS (Q33)**. `[CODE: constants-ZrbcxwnU.js]`

## Athena
Cerro's AI assistant, at `/ai`. You ask questions in plain language, and it can answer with charts. Past chats are kept. `[CODE: index-HbD8sL32.js, ai-history-sidebar-CRqdK7dF.js]`

## Related modules
Roles decide what everyone sees: [02-roles.md](../02-roles.md).
