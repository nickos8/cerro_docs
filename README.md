# Cerro docs

Notes to help a new junior developer learn Cerro quickly.

## What Cerro is

Cerro is a web system that a freight company uses to run its work. It records a customer's request to move cargo, then follows that cargo through pickup, warehouse, transfer, delivery and billing. `[MENU]`

**Example:** ABC Trading asks for 2 boxes to be moved from Manila to Cebu. Staff create a booking in Cerro, and each team updates the same shipment until the boxes arrive and the charges are billed.

Each company signs in through its own page, `/tenant/<company>`. Such a company is called a *tenant*. `[SCREEN: Login]`

## Who uses it

| Team | What they mainly do in Cerro |
|---|---|
| Customer Experience (Cx) | Create, reschedule and cancel bookings |
| Fleet | Pickup, warehouse receiving, delivery |
| Operations | Everything Fleet does, plus shipments, waybills and approvals |
| Finance | Billing, invoicing, collections, payables (from frontend code only, we had no account) |

Sources: `[PERM]` for the first three, `[MENU]` for Finance. Details are in [02-roles.md](02-roles.md).

## Reading order

- [ ] [01-glossary.md](01-glossary.md): the words you need first
- [ ] [03-main-flow.md](03-main-flow.md): one shipment from start to finish
- [ ] [02-roles.md](02-roles.md): who can do what, side by side
- [ ] Role guides, step by step: [Cx](roles/cx.md), [Fleet](roles/fleet.md), [Operations](roles/operations.md)
- [ ] Modules, one at a time: [Booking](04-modules/01-booking.md), [Shipping](04-modules/02-shipping.md), [Pickup](04-modules/03-pickup.md), [Receiving](04-modules/04-receiving.md), [Transfer](04-modules/05-transfer.md), [Delivery](04-modules/06-delivery.md), [Visibility](04-modules/07-visibility.md)
- [ ] Supporting modules: [Data Management](04-modules/08-data-management.md), [Finance, money in](04-modules/09-finance-money-in.md), [Finance, money out](04-modules/10-finance-money-out.md), [Dashboards and Reports](04-modules/11-dashboards-reports.md), [Admin and Settings](04-modules/12-admin-settings.md)
- [ ] [05-data-model.md](05-data-model.md): the main records and how they connect
- [ ] [06-architecture.md](06-architecture.md): how Cerro is built
- [ ] [07-mobile-map.md](07-mobile-map.md): how the planned mobile app matches the web app
- [ ] [08-find-a-feature.md](08-find-a-feature.md): look up any page or its code
- [ ] [99-questions.md](99-questions.md): what we still need to ask

## How to read the sources

Every claim has a source tag.

| Tag | Meaning |
|---|---|
| `[SCREEN: name]` | Seen on the live site while logged in, without submitting anything |
| `[TUTORIAL: name]` | Text from Cerro's own built-in tutorials, in `route-V31fb52N.js` |
| `[PERM]` | Permission list the site returned for our dummy accounts |
| `[MENU]` | Menu and page list in the main frontend file, `index-DsG6Y6mb.js` |
| `[CODE: file.js]` | Read in that built frontend file |
| `[API]` | Field names or headers in API responses to our dummy account. We never recorded the values |
| `[DESIGN: name]` | Screen in the Cerro Mobile prototype. It shows a plan, not a working app |
| `[GENERAL]` | Common logistics or software meaning, not something Cerro states |
| **GUESS (Q1)** | Not confirmed. The number points to a question in [99-questions.md](99-questions.md) |

The built files are served at `https://proto.cerrov5.wyred.tech/assets/<file>`. They were read on 2026-12-22. Names like `index-DsG6Y6mb.js` change when a new version is released, so an old link may stop working.

## What these docs do not cover

- We have **not** seen the backend code or the database.
- We did **not** save any form, so we never watched a status change happen.
- A permission shows what the site is told a role may do. We did not test whether the server enforces it.
