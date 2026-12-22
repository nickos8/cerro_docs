# 99. Questions for my senior

Most important first. Each GUESS in these docs points to a number here. Missing numbers were answered and removed.

## Main flow

**Q1. Which action sets each status?**
Our guess is the "Status after" column in [03-main-flow.md](03-main-flow.md#status-changes). The names are confirmed, but these triggers are not: Initiated, For pickup first and second attempt, Accepted by courier, Failed, Ready for shipment, CTL created, In-Transit, Delivery attempt.
Also: the sample data in the code has a status "ctl updated", but the screens show "CTL In-Progress". Are they the same?

**Q2. When does billing start?**
Can an HWB be billed as soon as it is created, or only after delivery? The code keeps a billing stage separate from the movement status, which suggests billing need not wait.

**Q4. What happens after a failed delivery, and is "Received at Destination" always required?**
The finished shipment we looked at did not appear to have that status.
Our guess: it goes back into a new delivery list. How many attempts are allowed, and when is cargo returned to the shipper?

## Roles

**Q5. Should Custodian and Supervisor have the same role?**
Both are `operations_l2_supervisor` with the same 76 permissions, so a Custodian can cancel waybills and approve delivery dates.

**Q6. What does each role do in real life?**
- Roles have levels 1 to 3. What does each level mean?
- Cx can open the Failed Pickup Updates page by direct link, but it is not in the menu. Should Cx reschedule failed pickups?

**Q7. What controls who can create a shipment?**
We saw no "create shipment" permission. Is access to the Shipping page enough?

**Q8. When does a target delivery date need approval?**
The For Approval tab has a "Review Target Delivery Date" action. Does every change need approval? Can the person who asked for it approve it?

**Q9. Which steps does a Spot shipment skip?**
It skips the booking calendar, but a spot shipment's timeline still showed pickup and warehouse statuses. Does staff do those steps, or does Cerro fill them in?

**Q10. How do the four payment terms change the process?**
Prepaid, Collect, On Account Shipper, On Account Consignee. Do they affect billing, or does only the client's credit limit matter?

**Q17. Should Cx be able to track shipments?**
The Cx account cannot open Visibility or Track and Trace.

**Q18. Can one HWB be split over several cargo transfers?**
The screens show "Remaining Qty" and "Out Qty", and the API stores an `out_qty` for each HWB on each transfer. That suggests yes.

## Module details

**Q20. What changes a booking's status?**
Open, Rescheduled, Ongoing, Cancelled, Closed, Pending. What is the difference between Open and Pending, and when does a booking close?

**Q21. What happens after a second failed pickup?**
We found no third attempt in the code.

**Q23. Can staff record a pickup or arrival that happened yesterday?**
The date pickers are set to block past days.

**Q26. Can time markers be saved before departure?**
The form requires actual times as well as estimates.

**Q27. How is a target delivery date rejected?**
A Rejected status exists, but the review window only offered Save and Approve.

## Finance and admin

**Q30. Is the finance flow in modules 9 and 10 right?**
We read it from the frontend code and never saw the screens.

**Q31. When is an Accounts Receivable entry created?**
Is it made for each billed SOA, and does someone create it by hand?

**Q32. Can one person create, approve and pay the same payable?**
The permissions are separate, but we have not seen the finance roles.

**Q33. Can two HWBs still share a number?**
There is an audit page for duplicates. Should new code always use the record ID instead of the HWB number?

## Data and architecture

**Q35. Do the database tables match the API names?**
Is `booking_meta` really one row per destination, and can one row have more than one HWB?

**Q36. What is the backend stack?**
It looks like Laravel with Sanctum. Which version, which main packages, and how is the frontend source organised?

## Mobile app

**Q37. Does the server support the offline design?**
Can it accept updates made earlier while offline, keep their original time, and refuse a second update for the same TN?

**Q38. What proof does a stop need, and which reasons are allowed?**
Is a photo required? Is a signature required for a failed stop? The web app has a long list of failure reasons, but the mobile design has only 4.

**Q39. Should a driver be able to sign out with unsent updates?**
The design warns that they will be lost. Would blocking sign-out until they are sent be safer?

**Q40. How do roles work on mobile?**
Does Cx use the app? When Ops updates a driver's stop, is it logged under the Ops user, or "on behalf of" the driver?

**Q41. What will the mobile app be built with, and which API will it use?**
Is it the same API as the web app? How will it log in, since the web app uses browser cookies? The design notes mention an existing driver app: does it stay, and can I see it?

## Access I need

**Q11.** Can I get read access to the frontend and backend repositories?

**Q12.** Can I get dummy accounts for Finance, Admin and Driver?

**Q13.** Is the data on `proto.cerrov5.wyred.tech` test data? May I create one shipment labelled `TEST` and follow it to delivery? That would answer most of Q1.

## Possible issues to report

Found while reading. None has been tested.

**Q29. Is the staff list inside the public frontend file real?**
The main frontend file contains a fixed list of 45 people with names, positions, stations and contact numbers. Anyone can download that file without logging in. If they are real people, this is a privacy problem and should be removed first. `[CODE: index-DsG6Y6mb.js]`

**Q34. Does the API return more personal data than screens need?**
The Receiving list returns the client's compliance record, which has bank account fields. Several lists return the full record of the staff member who created an item, including a date of birth field. We saw the field names only, so they may be empty. We did not see these fields on the Receiving screen. `[API]`

**Q14. Can the login redirect send users to another website?**
For a signed-in user, the home page follows a full web address given in `?redirect=`. We saw no list of allowed sites in that code. `[CODE: index-DsG6Y6mb.js]`

**Q15. Is the theme preview script meant to be on this site?**
The page loads `live-preview.min.js` from `tweakcn.com`, an outside site, with no integrity check. `[SCREEN: Login, page source]`

**Q19. Why are some uploaded documents missing?**
Some client and shipment attachments returned "404 not found" when their pages opened. `[SCREEN: Client details, Track and Trace]`

**Q28. The approval window shows a made-up name and tracking number**
Its heading always says the request came from the same sample person, for "TRK2026004", whatever shipment is open. The text is fixed in the code. An approver could be misled. `[CODE: index-BJHMnDoe.js]` `[SCREEN: Visibility]`

**Q16. Typos on screen**
"House Waybil List" `[SCREEN: Shipping]`, "CONSGINEE" `[SCREEN: Cargo Delivery List]` and "Doccumentation & Administrative Charges" `[CODE: index-Di_jnMEb.js]`.
