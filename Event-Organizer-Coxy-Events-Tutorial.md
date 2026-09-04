
<img width="1903" height="863" alt="image" src="https://github.com/user-attachments/assets/abec77a9-209f-4b79-9f41-e3c4697d21c6" />


**Coxy Events Organizer features**

1. **Organizer account and authentication** — Organizer Signup/Signin through the centralized Coxygen/Coxy Wallet identity flow; Organizer Coxy SSO return; Primary Email verification; profile completion; compatibility with existing Organizer accounts; coordinated logout so the Coxy Wallet/Coxygen session does not accidentally redirect authentication away from Events.  

2. **Organizer Profile** — Manage Organizer-specific profile information, Organization, Organizer ADA receiving address, admin theme and supported account settings. Shared Coxygen identity details can remain synchronized with the linked Primary Email profile. 

3. **Organizer dashboard / My Events workspace** — Shows only events owned by the signed-in Organizer and displays dashboard statistics such as **Owned Events, Confirmed RSVPs, Clock-ins and Open Enquiries**. Current workspace shortcuts include **Profile, Shared Info, Monetization, Moderation, Adverts, Create Event and Market**. 

4. **Create Event** — Create a complete event with title, category, date, timezone, start/end times, address, city, postal code, country, attendance format, description, banner, allowed participant countries, Gallery settings, referrals and optional ADA payment/donation configuration. In-person, online and hybrid events are supported, with private HTTPS meeting URLs for online/hybrid events. 

5. **Event themes and configuration** — Assign event category and theme, attendance mode, physical location, participant-country restrictions, event visibility and other event-specific configuration. Ownership checks prevent one Organizer from changing another Organizer's event. 

6. **Update Event** — Edit an existing owned event while keeping its Event ID and associated RSVP/attendance records. Organizer ownership is checked before event administration actions. 

7. **Deactivate Event** — Disable/cancel an event without losing the historical event data. Deactivated events are excluded from normal active/public workflows. The Organizer controls event status independently from attendee records. 

8. **View and share Event** — Open the public event page and distribute the public event link. Logged-out people who choose **Join Event** are routed through Signup/Signin and returned to the intended event flow afterward. 

9. **RSVP management** — Open event-specific **RSVP, check-in lists**, view confirmed participants, distinguish people who joined from people who actually attended, and manage participant eligibility. 

10. **Attendance management** — View Check-ins, Check-outs and attendance duration; distinguish confirmed RSVPs from checked-in attendees; handle event-day attendance; and support automatic session closure at the event deadline when appropriate. 

11. **Gatekeeper accounts** — Add Gatekeepers for individual events so venue staff can assist with attendance without receiving full Organizer administration privileges. A dedicated **Gatekeeper Guide** explains the workflow. 

12. **Gate Mode** — Gatekeeper/Organizer-assisted Check-in supports verified RSVP email lookup, eligibility checks, current venue nonce, attendance photo and optional GPS evidence. Duplicate Check-ins are prevented. 

13. **Venue nonce** — Each event has a rotating six-digit venue nonce generated from a ten-minute time bucket. It is exposed only to authenticated Organizer/Gatekeeper accounts while attendance is open; the immediately previous bucket is accepted around rotation boundaries. 

14. **Optional GPS attendance evidence** — GPS does not block attendance. If captured, the Organizer can see participant coordinates, calculated distance from the configured venue and inside/outside-radius evidence; the information is also available in exports. 

15. **Participant blocking and reactivation** — Block/unblock a participant for an event, record an optional reason, deactivate a venue no-show and reactivate the participant later. 

16. **Attendance Gallery moderation** — Organizer controls can hide inappropriate Check-in attendee images from the public Attendees Gallery and restore them later. Participant privacy controls cannot override an explicit Organizer moderation decision.  

17. **Event Attendees** — Manually add attendees who were not captured through the normal RSVP/Check-in flow. Organizer can enter full name, country, event date/time and photo, then update the record/photo, deactivate it from the public Gallery or reactivate it later. These records remain ownership-protected and are labelled **Added by Organizer**. 

18. **Event Photos** — Bulk upload Organizer event photographs separately from attendee Check-in evidence. Current implementation supports up to **50 photos per selection**, up to **15 MB per photo**, batch caption/date-time, later caption editing, Hide/Restore and automatic Public Gallery enablement for published events. 

19. **Public Event Videos** — Organizer can upload multiple public event videos independently of Participant Shared Audio/Video. Current uploader supports up to **12 videos per batch** and an application limit of **500 MB per video**; Organizer controls include Hide/Restore and Delete. Videos can appear in Gallery Public Event Videos and on the public Event page. 

20. **Public Gallery control** — Organizer can enable/disable an event's public Gallery. Gallery content includes Attendees, Participant public photos, Organizer Event Photos, Shared Text and Shared Audio/Video; disabling the event Gallery suppresses its public attendee material. 

21. **Participant public-post permissions** — For each owned event the Organizer can independently allow or disable new Participant **Public Text, Public Audio and Public Video** submissions. Private Participant content remains separate.  The settings API is Organizer-only, event-ownership protected and CSRF protected. 

22. **Public-content moderation** — Organizer has a Moderation area for public-content reports and controls associated with content published within their events. The Community Commerce Organizer area includes **Reported public content** moderation. 

23. **Participant management from attendance lists** — Organizer can review participant state, attendance evidence, Gallery status and event-specific actions from the RSVP/Check-in interface rather than managing everything from separate records. 

24. **Enquiries** — Participants can submit event enquiries and the owning Organizer can open and review the event-specific enquiry list, including participant name/email, message, time and status. 

25. **Referral configuration and accounting** — Organizer can enable event referrals and configure event referral rewards/credits. Participant referral rewards depend on qualifying checked-in participation rather than merely clicking a referral link. 

26. **Export attendees** — Export attendance information for reporting and impact records, including RSVP/attendance information, Check-in/Check-out duration and available GPS/distance evidence. 

27. **Event NFT minting** — Mint a one-shot Cardano **Event NFT** with quantity exactly one and CIP-721 metadata describing the event. Metadata can contain Event ID, title, category, theme, attendance format, date/time, address, country scope, Organizer and event image. 

28. **Organizer-controlled NFT vault** — Event and Attendance NFTs can be locked to a validator derived from the Organizer's receiving wallet so future spending requires the Organizer wallet signature. The server does not need the Organizer's private keys. 

29. **Pending Attendance NFT minting** — Attendance is saved independently from blockchain signing. When a Participant cannot mint during Check-in, an Organizer can later mint the pending Attendance NFT from the attendance administration interface. 

30. **ADA event entry fees** — Organizer can make an event free or ADA-paid, specify an entry fee and configure the Organizer ADA receiving address. Payment submission is separated from venue eligibility so Organizer staff can confirm or waive payment before Check-in. 

31. **ADA donations** — Organizer can enable event donations separately from entry fees, with payments directed to the configured Organizer ADA receiving address. 

32. **Browser-side wallet security** — Cardano transaction construction/signing remains browser-side. PHP/MySQL does not receive wallet seed phrases, private keys or decrypted signing material. 

33. **Shared Info** — Organizer has a dedicated **Shared Info** area for Organizer/event information sharing, separate from the public Gallery and Marketplace. This remains a first-class dashboard action alongside Profile, Monetization and Moderation. 

34. **Event monetization** — Organizer → **Monetization** includes Audio subscription limits, Video add-ons, legacy paid event resources, advert campaigns and public-content moderation. Event-specific subscription flows remain ADA-based. 

35. **General Coxy Marketplace seller** — Organizer can sell event merchandise, gifts, clothing/caps, graphics, souvenirs, transport, catering, venue services, training material, digital products and other goods/services. 

36. **Marketplace payment methods** — Seller listings can support hosted debit/credit-card checkout, ADA through Coxy Wallet, ADA through Lace/CIP-30, BTC and ETH, depending on seller configuration. Physical items can also have shipping charges. 

37. **Marketplace listing management** — Create products/services, maintain **My Shop**, update/pause/reactivate/delete listings, configure prices/payment destinations and manage stock/shipping where applicable. The Marketplace is independent of legacy event-resource sales. 

38. **Marketplace orders and fulfilment** — Organizer/seller can review orders, confirm payments, process sales, mark shipments, record carrier/tracking information and mark delivery complete. 

39. **Advert campaigns** — Create advertising campaigns using image/GIF creative, target URL and campaign duration. Adverts rotate through Coxy Events advertising positions, while the campaign interface tracks activity such as impressions/clicks and status.  

40. **Multi-tenant security** — Organizer event administration is ownership-scoped. Event updates, NFT operations, attendee administration, payments, blocking, enquiries, nonce access, Gate Mode and exports re-check the owning Organization/User/Email instead of relying only on the Event ID. 

## Organizer — step-by-step guide to using the current features

The Organizer dashboard is the central **My Events** workspace and currently includes shortcuts such as **Profile, Shared Info, Monetization, Moderation, Adverts, Create Event and Market**. 

### 1. Organizer account and authentication

1. Open **Organizer** from the Coxy Events top menu.
2. Choose **Signup** if you do not yet have a Coxy account, or **Signin** if you already have one.
3. For signup, complete the Coxy account registration and verify your **Primary Email**.
4. Create/connect the Coxy Wallet if required by the central signup flow.
5. Return to Coxy Events through the Organizer SSO callback.
6. Sign in using your Coxy Wallet PIN.
7. After successful authentication, Coxy Events opens your Organizer workspace.
8. When finished, use **Sign out** so both the Coxy Events Organizer session and coordinated Coxy/Coxygen session are cleared.

### 2. Organizer Profile

1. Sign in as Organizer.
2. Open **Organizer → Profile**.
3. Review your name and organization.
4. Check your Primary Email.
5. Enter or update the Organizer ADA receiving address.
6. Update Organizer-specific settings such as the admin theme where available.
7. Save changes.
8. If shared identity fields belong to your central Coxy profile, update them through the linked identity flow rather than creating conflicting values inside Events.

### 3. Organizer dashboard / My Events

1. Sign in.
2. Open **Organizer**.
3. The default page is **My Events**.
4. Review the dashboard counters:

   * Owned Events
   * Confirmed RSVPs
   * Clock-ins
   * Open Enquiries
5. Use the shortcuts for **Profile, Shared Info, Monetization, Moderation, Adverts, Create Event and Market**.
6. Scroll down to see your individual event cards and their event-specific controls. 

### 4. Create Event

1. Open **Organizer → Create Event**.
2. Enter the event title.
3. Select the category.
4. Choose the event theme.
5. Select the attendance format:

   * In person
   * Online
   * Hybrid
6. Upload the banner/event image.
7. Enter the event date.
8. Select the timezone.
9. Enter start and end times.
10. For a physical event, complete:

    * Street address
    * Town/city
    * ZIP/postal code
    * Country
11. Add the event description.
12. Select allowed Participant countries if restrictions are required.
13. Configure the Public Gallery setting.
14. Configure referrals if required.
15. Configure ADA entry payment or donations if required.
16. For online/hybrid events, enter the private HTTPS meeting URL.
17. Review the details.
18. Save/create the event.
19. The system assigns its Event ID. 

### 5. Event themes and configuration

1. Open **Organizer → My Events**.
2. Locate the required event.
3. Choose **Update Event** or the event configuration action.
4. Change the category, theme or attendance format.
5. Update location/country settings where needed.
6. Change Participant-country restrictions.
7. Review event visibility/public Gallery settings.
8. Save.
9. The configuration applies only to your event; Organizer ownership checks prevent another Organizer from changing it. 

### 6. Update Event

1. Open **My Events**.
2. Find the event.
3. Click **Update Event**.
4. Edit the required fields.
5. Do not create another event simply to correct an existing one.
6. Save the changes.
7. The existing Event ID, RSVPs and attendance records remain connected to that event. 

### 7. Deactivate Event

1. Find the event in **My Events**.
2. Click **Deactivate Event**.
3. Confirm the action if prompted.
4. The event is removed from normal active/public workflows.
5. Historical event, RSVP and attendance information remains stored.
6. Use reactivation/restoration controls if the current interface makes them available. 

### 8. View and share Event

1. Open **My Events**.
2. Find the event.
3. Click **View, share Event**.
4. Review the public event page exactly as a visitor would see it.
5. Use **Copy Link** to copy the public event URL.
6. Share the URL by WhatsApp, email, social media or another channel.
7. A logged-out visitor who chooses **Join Event** is taken through the Coxy Signup/Signin flow and returned to the intended event afterwards. 

### 9. RSVP management

1. Find the event in **My Events**.
2. Click **RSVP, check-in lists**.
3. Review confirmed RSVPs.
4. Identify participants who joined but have not yet attended.
5. Review attendance/check-in state.
6. Check eligibility where required.
7. Use the event-specific participant controls rather than modifying database records manually. 

### 10. Attendance management

1. Open **RSVP, check-in lists** for the event.
2. Review who has checked in.
3. Review Check-in time.
4. Review Check-out time.
5. Review calculated attendance duration.
6. Compare confirmed RSVPs with actual attendance.
7. Handle incomplete attendance records where your administrative controls permit it.
8. After the event, use the finalized attendance record for reporting.
9. Where configured, the event deadline can close the attendance session automatically. 

### 11. Add a Gatekeeper

1. Open the relevant event.
2. In the **Team / Status** controls, choose **Add Gatekeeper**.
3. Enter the Gatekeeper details requested by the form.
4. Create the Gatekeeper account.
5. Give the Gatekeeper the temporary/login credentials through a secure channel.
6. Tell them which event they are authorized to work on.
7. Direct them to **Gatekeeper Guide** before event day.
8. The Gatekeeper receives attendance-operation access without receiving full Organizer administration. 

### 12. Use Gate Mode

1. Organizer or Gatekeeper signs in.
2. Open the correct event.
3. Select **Gate Mode**.
4. Enter the Participant's verified RSVP email.
5. Check eligibility.
6. Enter the current six-digit venue nonce.
7. Take/upload the attendance photograph.
8. Capture GPS if available.
9. Submit the Check-in.
10. Coxy Events records the attendance and prevents duplicate Check-ins. 

### 13. Venue nonce

1. Open the event while signed in as Organizer/Gatekeeper.
2. Select **Venue nonce**.
3. Read the current six-digit code.
4. Give the code only to people who need it for that event's attendance flow.
5. The nonce rotates every ten minutes.
6. Around a rotation boundary, the immediately previous code may still be accepted according to the event validation rules.
7. Do not post the nonce permanently on a public page. 

### 14. GPS attendance evidence

1. Configure the event's physical venue coordinates where applicable.
2. During Check-in, the Participant/Gatekeeper chooses **Capture GPS**.
3. Permit the browser to obtain the device location.
4. Coxy Events saves the captured coordinates.
5. The system can calculate distance from the configured venue.
6. Review this information from the Organizer attendance records.
7. GPS outside the configured radius should be treated as evidence for review, not an automatic attendance rejection.
8. GPS data can also be included in exports. 

### 15. Block or reactivate a Participant

1. Open the event's participant/attendance controls.
2. Locate the Participant.
3. Select **Block participant**.
4. Enter an optional reason where provided.
5. Confirm.
6. The Participant becomes blocked for that event.
7. For a no-show, use the relevant deactivation control where applicable.
8. If the decision changes, locate the Participant again and use **Unblock/Reactivate**. 

### 16. Moderate Attendee Gallery photos

1. Open the event's attendee/attendance management.
2. Locate the public Check-in photograph.
3. If the image should not remain public, select the Organizer hide/moderation action.
4. Confirm.
5. The image stops appearing in the public **Gallery → Attendees** area.
6. If it becomes appropriate to show it again, use **Restore**.
7. Organizer moderation takes precedence over a Participant attempting to make a moderated image public. 

### 17. Manually add Event Attendees

1. Open the required event.
2. Open the Organizer attendee-management tool.
3. Select **Add Attendee**.
4. Enter:

   * Full name
   * Country
   * Event date/time where requested
5. Upload the attendee photo.
6. Save.
7. The record appears in the public Attendees Gallery as **Added by Organizer** when active/public.
8. To correct it later, use **Update**.
9. To remove it from the public Gallery without destroying the historical record, use **Deactivate**.
10. Use **Reactivate** if it should become public again. 

### 18. Upload Event Photos

1. Find the event.
2. Click **Event Photos**.
3. Select the public Organizer photo uploader.
4. Choose up to **50 photos in one selection**.
5. Each source image can be up to **15 MB**.
6. Optionally assign a common date/time.
7. Add a caption.
8. Start the upload.
9. The files are uploaded individually rather than as one huge request.
10. After upload you can:

    * Edit captions
    * Hide
    * Restore
11. Published events can have their Public Gallery enabled automatically when public Organizer photos are added/restored. 

### 19. Upload Public Event Videos

1. Open the Organizer event card.
2. Open **Event Photos / Event Videos** or the available Event Video control.
3. Choose the required event.
4. Select the videos.
5. Upload up to **12 videos per batch**.
6. Keep each video within the current **500 MB application limit**.
7. Wait for all video uploads to complete.
8. Check the public event page.
9. Check **Gallery → Public Event Videos**.
10. From Organizer controls you can later:

    * Hide
    * Restore
    * Delete
11. These are Organizer Event Videos and remain separate from Participant Shared Audio/Video. 

### 20. Enable or disable an Event's Public Gallery

1. Open **My Events**.
2. Locate the event.
3. Open its Gallery/public visibility setting.
4. Turn **Public Gallery** on to publish eligible material.
5. Save.
6. Public material can include Attendees, Participant public photos, Organizer Event Photos, Shared Text and Shared Audio/Video.
7. To remove the event from public Gallery presentation, disable its Public Gallery.
8. Save again. 

### 21. Control Participant public posts

1. Find your event.
2. Click **Participant public posts**.
3. Load the event's publishing settings.
4. Independently enable or disable:

   * Public Text
   * Public Audio
   * Public Video
5. Save.
6. Disabled types cannot receive new public Participant submissions for that event.
7. Participant **Private** content remains separate and should not be disabled by these public-post switches. 

### 22. Public-content moderation

1. Open **Organizer → Moderation**.
2. Review **Reported public content**.
3. Open each report.
4. Review the media/post and the report reason.
5. Determine whether it belongs to one of your events.
6. Use the available moderation action such as hide/deactivate/remove where appropriate.
7. Keep legitimate content active.
8. Revisit/restoration controls if a moderation decision is later reversed. 

### 23. Participant management from attendance lists

1. Open **RSVP, check-in lists**.
2. Search/find the Participant.
3. Review RSVP status.
4. Review Check-in state.
5. Review attendance evidence.
6. Review public Gallery state.
7. Use the event-specific action available for that Participant, such as block, moderation or attendance administration.
8. This reduces the need to jump between unrelated administration screens. 

### 24. Enquiries

1. Open **My Events**.
2. Locate the event.
3. Click **Enquiries**.
4. Review incoming messages.
5. Check:

   * Participant name
   * Email
   * Message
   * Date/time
   * Status
6. Handle the enquiry using your normal Organizer communication process.
7. Update the enquiry status where that control is available. 

### 25. Configure referrals

1. Open the event configuration/update screen.
2. Enable **Referrals**.
3. Set the referral reward/credit amount.
4. Save.
5. Participants can then obtain/use their event referral link.
6. After referrals occur, review referral accounting from the Organizer tools.
7. Rewards should be based on qualifying checked-in participation rather than merely link clicks. 

### 26. Export Attendees

1. Find the event.
2. Click **Export attendees**.
3. Download the generated attendance export.
4. Use the export for reporting, funder evidence or impact measurement.
5. Depending on the available data, the export can include:

   * RSVP data
   * Attendance state
   * Check-in time
   * Check-out time
   * Attendance duration
   * GPS coordinates
   * Distance evidence
6. Keep exported personal information securely. 

### 27. Mint the Event NFT

1. Complete the event configuration first.
2. Verify your Organizer email.
3. Ensure the Organizer Coxy Wallet is available.
4. Locate the event's **Mint Event NFT** control.
5. Open the wallet transaction flow.
6. Review the CIP-721 metadata.
7. Typical metadata can include:

   * Event ID
   * Title
   * Category
   * Theme
   * Attendance format
   * Date/time
   * Address
   * Country
   * Organizer
   * Event image
8. Enter the Coxy Wallet PIN only inside the wallet signing interface.
9. Approve/sign the transaction.
10. Submit it to Cardano.
11. Coxy Events records the transaction hash, policy information and the quantity-one Event NFT. 

### 28. Organizer-controlled NFT vault

1. Configure the Organizer receiving wallet/address.
2. During the applicable Event/Attendance NFT setup, use the Organizer-controlled validator configuration.
3. The validator is associated with the Organizer's wallet credential.
4. Mint/store the token according to the event's blockchain flow.
5. Future spending requires the Organizer wallet authorization.
6. The Organizer enters the PIN/signing approval inside Coxy Wallet.
7. Coxy Events/PHP does not need the Organizer's private key. 

### 29. Mint a pending Attendance NFT

1. Open the event's attendance administration.
2. Find an attendance record whose attendance succeeded but whose NFT mint did not complete.
3. Confirm that the attendance record is valid.
4. Select the pending **Attendance NFT** mint action.
5. Open the Coxy Wallet signing flow.
6. Review the transaction.
7. Enter the Organizer wallet PIN where applicable.
8. Sign/submit.
9. Record the resulting transaction.
10. The existing attendance record remains independent of whether the blockchain mint was delayed. 

### 30. Configure ADA event entry fees

1. Open **Create Event** or **Update Event**.
2. Enable the event payment/entry-fee option.
3. Enter the required ADA amount.
4. Confirm the Organizer ADA receiving address.
5. Save the event.
6. Participants pay through the supported Cardano payment flow.
7. Before Check-in, Organizer/Gatekeeper can review payment status.
8. Where administrative policy allows it, payment may be confirmed or waived without changing the Participant's core attendance record. 

### 31. Enable ADA donations

1. Open the event configuration.
2. Enable **Donations**.
3. Confirm the Organizer ADA receiving address.
4. Save.
5. Participants can then use the event donation action.
6. Donation transactions are directed to the configured Organizer address.
7. Donations remain separate from required event entry fees. 

### 32. Wallet security during Organizer transactions

1. Initiate the relevant Cardano operation from Coxy Events.
2. Coxy Events prepares the required transaction request.
3. Coxy Wallet opens the signing boundary.
4. Review what will be signed.
5. Enter the wallet PIN only inside the wallet interface.
6. Approve.
7. The wallet signs and submits.
8. Never enter a seed phrase/private key into an Organizer form.
9. PHP/MySQL should never receive decrypted wallet signing material. 

### 33. Shared Info

1. Open **Organizer → Shared Info**.
2. Select the appropriate event or sharing context.
3. Enter the information you need to share.
4. Choose the recipient/visibility options provided by the sharing interface.
5. Attach supported information/media where required.
6. Submit.
7. Keep this separate from information intended for the public Gallery or Marketplace. 

### 34. Event Monetization

1. Open **Organizer → Monetization**.
2. Select the required event.
3. Choose the monetization function you want to manage:

   * Audio subscription limits
   * Video add-ons
   * Legacy paid event resources
   * Advert campaigns
   * Public-content moderation
4. Configure the relevant price/limit.
5. Save.
6. Event-specific subscriptions continue to use the ADA-based event flow. 

### 35. Sell through the General Coxy Marketplace

1. Open **Organizer → Market** or **Sell in Marketplace**.
2. Choose **Sell an item**.
3. Select the product/service category.
4. Enter:

   * Title
   * Description
   * Images/media
   * Price
   * Stock/availability
5. Products may include merchandise, gifts, clothing/caps, graphics, souvenirs, transport, catering, venue services, training material, digital products and other goods/services.
6. Configure available payment methods.
7. Configure shipping if the item is physical.
8. Publish the listing. 

### 36. Configure Marketplace payment methods

For each listing:

1. Open/edit the Marketplace product.
2. Enable only the payment methods you can actually receive.
3. Possible configured methods include:

   * Hosted debit/credit-card checkout
   * ADA via Coxy Wallet
   * ADA via Lace/another CIP-30 wallet
   * BTC
   * ETH
4. Enter the correct receiving destination/provider details.
5. For physical products, enter shipping/delivery charges.
6. Save.
7. Test the payment destination before relying on the listing for real sales. 

### 37. Manage Marketplace listings

1. Open **Market → My Shop**.
2. Locate the product/service.
3. To change it, select **Update/Edit**.
4. Change title, description, price, stock, payment or shipping settings.
5. Save.
6. If temporarily unavailable, use **Pause/Deactivate**.
7. To return it to the Marketplace, use **Reactivate**.
8. Use **Delete** when the listing should be permanently removed from your shop.
9. Marketplace listings remain separate from older event-specific paid resources. 

### 38. Marketplace orders and fulfilment

1. Open **Marketplace orders**.
2. Select an order.
3. Check buyer/order information.
4. Verify the payment status.
5. Confirm the order.
6. Prepare/process the item or service.
7. For physical goods, mark the order as shipped.
8. Enter:

   * Carrier
   * Tracking number
9. When delivery is confirmed, mark the order **Delivered/Complete**.
10. Keep transaction and fulfilment history for seller records. 

### 39. Create an Advert campaign

1. Open **Organizer → Adverts**.
2. Choose **Create Campaign**.
3. Upload the image/GIF creative.
4. Enter the target URL.
5. Select/configure campaign duration.
6. Complete the required campaign payment where applicable.
7. Activate the advert.
8. Coxy Events can rotate the advert through available advertising positions.
9. Return to the campaign dashboard to review:

   * Status
   * Impressions
   * Clicks
   * Campaign activity
10. Pause/end the campaign when required. 

### 40. Multi-tenant Organizer security

There is normally nothing special you have to switch on for this. Use the normal Organizer controls:

1. Sign in with your own Organizer identity.
2. Work only from **My Events**.
3. Open an event through its Organizer event card.
4. Perform updates, NFT operations, attendee management, payments, blocking, enquiries, nonce operations, Gate Mode and exports from there.
5. The backend should independently verify the owning Organization/User/Email before permitting the operation.
6. An Event ID by itself must never be treated as proof that an Organizer owns an event. 

The practical Organizer workflow is therefore:

**Sign in → Create Event → Configure/Publish → Share/Collect RSVPs → Add Gatekeepers → Run Check-in → Manage Attendees → Upload Photos/Videos → Moderate Public Content → Export Results → Use Cardano/NFT features → Monetize/Advertise/Sell → Archive the Event.**

