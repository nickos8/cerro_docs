# 07. Mobile map

How the planned Cerro Mobile app matches the web app, screen by screen.

> **This is a design, not a finished app.** The source is the prototype project "Cerro Mobile (Copy)", exported on 2026-12-21. It shows what is planned. Nothing here proves that the app or its API exists.

`[DESIGN: name]` means a screen file in that project, and `[DESIGN: notes]` means the designer's written notes. Other tags are in the [README](README.md#how-to-read-the-sources).

## Two apps in one
The app opens a different home page depending on your role, using the same permissions as the web app. `[DESIGN: notes]`

| | Ops staff | Driver or helper |
|---|---|---|
| Sees | Bookings, clients, shipping, transfer, pickup, delivery, visibility | Only their own pickup, delivery and inbound manifests |
| Main job | Run the shipment | Mark each stop successful or failed |
| Home screen | `Main` | `DriverHome` |

Finance is left out on purpose. `[DESIGN: notes]` The notes don't mention Cx: **GUESS (Q40)** that Cx gets the booking screens.

*Example: driver Pedro signs in and sees 3 pickups and 4 deliveries. He cannot see other drivers' work.*

## Ops screens

| Mobile screen | Design file | Web module |
|---|---|---|
| Booking calendar, create booking | `Booking`, `NewBooking`, `BookingConsignee` | [Booking](04-modules/01-booking.md) |
| Add client | `AddClient` | [Data Management](04-modules/08-data-management.md) |
| Pickup: create, update, list | `CreatePickup`, `OpsPickups`, `AdminPickupManifest`, `PickupList`, `PickupManifestDoc` | [Pickup](04-modules/03-pickup.md) |
| Print labels, one per piece | `TnLabels` | [Pickup](04-modules/03-pickup.md) |
| Receiving | `AdminInbound` | [Receiving](04-modules/04-receiving.md) |
| Shipping and HWB | `Shipping`, `HwbDocument` | [Shipping](04-modules/02-shipping.md) |
| Transfer destination | `CreateTransfer`, `TransferList`, `Transfer` | [Transfer](04-modules/05-transfer.md) |
| Inter-origin transfer | `CreateIot`, `IotList` | [Transfer](04-modules/05-transfer.md) |
| Delivery: create, update, list | `CreateDelivery`, `OpsDeliveries`, `AdminDeliveryManifest`, `DeliveryList` | [Delivery](04-modules/06-delivery.md) |
| Shipments, details, visibility | `Shipments`, `ShipmentDetail`, `Visibility` | [Visibility](04-modules/07-visibility.md) |
| Pre-alerts (cargo on its way to your hub) | `Incoming` | We found no web page with this name |
| Athena chat | `Athena` | [Admin and Settings](04-modules/12-admin-settings.md) |

The shared sign-in page is `Login`, and the Ops settings page is `More`.

"Transfer destination" is the design's name for the cargo transfer (CTL).

## Driver screens

| Screen | Design file |
|---|---|
| Update check when the app opens | `DriverLaunch` |
| Pickup list, then one manifest | `DriverPickups`, `DriverPickupManifest` |
| Delivery list, then one manifest | `DriverDeliveries`, `DriverManifest` |
| Inbound: accept items | `DriverInbound` |
| Settings | `DriverSettings` |

## The driver's main task

```mermaid
flowchart TD
    A["Open a manifest"] --> B["Slide a stop,<br/>or scan its barcode"]
    B --> C{"Result?"}
    C -- Successful --> D["1. Who received it<br/>2. Photo<br/>3. Signature"]
    C -- Failed --> E["1. Reason and remarks<br/>2. Photo<br/>3. Signature, if anyone is there"]
    D --> F["Saved on the phone"]
    E --> F
    F --> G["Sent when online"]
```

`[DESIGN: DriverManifest, DriverPickupManifest, DriverHome]`

*Example: Pedro slides HWB-0001 to successful, chooses "Received By Consignee", takes a photo, and the receiver signs on the phone.*

## Working without signal
This is the biggest difference from the web app.

1. **First sign-in:** the app downloads everything it needs. Drivers get only their assigned stops, maps and reason lists. `[DESIGN: Sync, SyncDriver]`
2. **Each time it opens:** it downloads only what changed. With no signal, it opens with the last saved data. `[DESIGN: notes]`
3. **While you work offline:** updates are saved on the phone, with a count of how many are waiting. `[DESIGN: DriverHome]`
4. **Back online:** they are sent automatically. The Sync logs page (for Ops) shows sent, waiting and failed updates. `[DESIGN: SyncLogs]`

**If two people update the same TN,** the first one wins. The second is marked "Already inputted" and is not sent again. `[DESIGN: SyncLogs]`

*Example: Pedro marks TN-0001 as picked up while offline. Ops had already done it from the office. When Pedro's phone reconnects, the log shows "Already inputted".*

These are design ideas. Whether the server supports them is a **GUESS (Q37)**.

## Where the design and the web app differ

| Topic | Web app | Mobile design |
|---|---|---|
| Proof of delivery | One file, called optional `[TUTORIAL: Delivery]` | Photo and signature steps |
| Failed delivery reasons | A long list `[CODE: index-Cn6XzvOw.js]` | Only 4 `[DESIGN: DriverManifest]` |
| Finding a shipment | Choose it from a list | Also by scanning a barcode |
| Offline use | We found none | Yes |

## Gaps to settle before building

- **Is the photo required?** One screen says a failed delivery needs a reason, photo and signature. In the prototype you can submit without a photo, and a failed delivery without a signature. **(Q38)** `[DESIGN: OpsDeliveries, DriverManifest]`
- **Signing out can lose work.** Driver settings warns that updates not yet sent will be lost. **(Q39)** `[DESIGN: DriverSettings]`
- **Who gets the credit for an Ops update?** The notes say "by admin, on behalf of driver", with an "Updating as admin" banner. The scan screens say it is logged "under your name", and we didn't find the banner. **(Q40)** `[DESIGN: notes, OpsPickups, OpsDeliveries]`
- **Reasons don't match.** Mobile must send reasons the server accepts. **(Q38)**

## What to learn first
Start with one small path: driver sign-in, one manifest, one successful delivery, then the same thing offline. It covers login, lists, a form, the camera and sync. `[GENERAL]`

The API calls for each step are in the web module guides above. Which of them mobile will use, and how it will log in, is a **GUESS (Q41)**.
