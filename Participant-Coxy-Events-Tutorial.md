
<img  alt="image" src="https://github.com/user-attachments/assets/dd6bfb27-111f-425b-8b38-1ffb537add07" />


**Coxy Events Participant feature**, including the Participant dashboard, attendance, media, Gallery interaction, Cardano features, history, referrals and Marketplace.

1. **Participant Signup** — Create a Participant identity through the Coxygen/Coxy Wallet onboarding flow. The older standalone Coxy Events account path remains available for compatibility where enabled.  

2. **Participant Signin** — Sign in from the Participant menu and return automatically to the Participant/Event flow after Coxygen/Coxy Wallet authentication. The Coxy Events bridge uses the authenticated identity without receiving wallet secrets. 

3. **Optional standalone account compatibility** — Existing Participant email/password accounts can continue to work independently of Coxygen when that compatibility path is retained. 

4. **Optional Coxygen account linking** — A standalone Participant can explicitly link the local Coxy Events account to a matching Coxygen Primary Email rather than having accounts silently linked by email. 

5. **Linked-account email 2FA** — Linked accounts can require a six-digit email code on new Coxy Events logins. Codes expire after ten minutes, incorrect attempts are limited and resend is rate-limited. 

6. **Participant Profile** — Maintain Participant identity information such as name, email, country, short bio and relevant account/profile settings. Standalone accounts retain locally editable profiles. 

7. **Primary Email verification** — Participant identity and event operations can use verified Primary Email as a trusted event-account identity. 

8. **Event discovery** — Browse available events from **Gallery → Browse events**. 

9. **Event search** — Search events by text and Event ID. 

10. **Category filtering** — Browse/filter events by event category. 

11. **Country, month and year filtering** — Public browsing supports Event ID, country, category, month, year and search filters. 

12. **Related events** — Participants can discover events related by category rather than only browsing the full event list. 

13. **View Event** — Open a full public event page with the Organizer, date, time, location and other event information.

14. **Join Event / RSVP** — Join from a public event card or event page. If authentication is required, the Participant is returned to the original event after Signup/Signin. 

15. **In-person / online / hybrid RSVP** — Hybrid events allow the Participant to select the supported attendance format while joining. 

16. **Private online meeting access** — Verified Participants who RSVP to an online/hybrid event can receive the private event link without exposing it through public event discovery. 

17. **My Events** — Participant History shows the events the user has joined and their RSVP state.

18. **Opt out** — A Participant can withdraw from a joined event before attendance without deleting historical attendance that may already exist. 

19. **Who joined** — View the permitted names of other Participants who joined the same event. The History/event card exposes this as a dedicated action. 

20. **Participant ID** — Joined-event records can display the Participant's event/account identifier alongside the RSVP.

21. **Attendance history** — Keep a record of past events attended rather than losing the event after it has finished. 

22. **Event Check-in** — A joined Participant can Check in during the permitted event window. Current attendance rules use the event date/time and Organizer access configuration. 

23. **Two-hour Check-in window** — The established event rules open normal Check-in around two hours before the scheduled start on the event's local date. 

24. **Venue nonce support** — Event attendance can use the Organizer's rotating six-digit venue nonce. The Participant menu also exposes the Participant nonce view where the Organizer has enabled it. 

25. **Optional GPS evidence** — Location can be captured during attendance, but GPS denial, missing GPS or being outside the reference radius does not automatically block an otherwise valid Check-in. 

26. **Check-in attendance photo** — Capture/upload attendance evidence during Check-in.

27. **Check-in photo privacy** — A signed-in Participant can keep their attendance image Private or make it Public in **Gallery → Attendees**. 

28. **Replace Check-in photo** — Participants can replace their own Check-in photo later. 

29. **Public → Private attendance-photo switch** — A Participant can withdraw public visibility from their own attendance image. Organizer moderation remains authoritative for images an Organizer has explicitly hidden. 

30. **Check-out** — Record when the Participant leaves the event and calculate attendance duration. 

31. **Automatic missed Check-out handling** — Where configured, an attendance session can be finalized at the event deadline when the Participant does not manually Check out. 

32. **Gatekeeper-assisted Check-in** — A Gatekeeper can Check in an eligible Participant who does not have a suitable smartphone/device while preserving that Participant's attendance record. 

33. **Onchain Check-in** — A signed-in Participant can use the Cardano-enabled Check-in flow where enabled. Coxy Events saves attendance evidence first and wallet signing occurs through Coxy Wallet. 

34. **Two Clock-in Proof Tokens** — The current Preprod proof flow can mint exactly **2 Clock-in Proof Tokens** into the Participant wallet. 

35. **Onchain Check-out** — Cardano-enabled Check-out can record a wallet-signed proof transaction as well as attendance duration. 

36. **Two Clock-out Proof Tokens** — The current Preprod proof flow can mint exactly **2 Clock-out Proof Tokens**. 

37. **Attendance NFT path** — The existing Attendance NFT functionality remains separate from the newer Clock-in/Clock-out proof-token workflow; one does not simply overwrite the other. 

38. **Coxy Contest integration** — A successful unique Onchain attendance transaction can qualify for the normal Contest transaction points when a Coxy Contest round is active. 

39. **Wallet-secret isolation** — Coxy Events does not receive the Participant's seed phrase, mnemonic or private keys when Cardano transactions are approved. 

40. **Event Notes / Journal** — Keep event-specific personal notes rather than mixing them with public social content. 

41. **Event Photos** — Upload Participant event-memory photographs with the available Private/Public visibility options.

42. **Public Participant Photos** — Publish event photographs into **Gallery → Public**, distinct from attendance evidence. 

43. **Private Participant Photos** — Keep personal/event-memory photos private rather than publishing them into Gallery.

44. **Update own public photo** — A Participant can replace their own public photo while retaining the same Event ID and uploader identity. 

45. **Remove own public photo** — Remove a Participant-owned image from the Coxy Events Public Gallery. Server-side ownership checks prevent one Participant from deleting another Participant's media. 

46. **Shared Text** — Publish event-scoped text publicly or keep text private. Public posts identify the Participant who shared them. 

47. **Private Shared Information** — Private Participant information remains available only to the Participant/authorized sharing flow rather than automatically becoming public.

48. **Shared-information inbox / sent views** — Private sharing includes Participant-side received/sent information views. 

49. **Public Audio** — Upload audio for an event and publish it into Shared Audio/Video if the Organizer permits public Participant audio.

50. **Private Audio** — Keep Participant audio private when public sharing is not wanted.

51. **Public Video** — Upload Participant event video and publish it in Shared Audio/Video if public video is enabled for that event.

52. **Private Video** — Keep Participant event video private.

53. **Large Participant media uploads** — The established Participant media stack supports up to **120 MB** for audio and video; audio supports up to 15 minutes and video up to 5 minutes with the established video dimension/aspect rules. 

54. **Participant-public-post Organizer controls** — Public Participant Text, Audio and Video remain subject to the Organizer's settings for that event; private content remains available even when a public type is disabled. 

55. **Remove own public Audio/Video** — Participant-owned Shared Audio/Video cards provide owner controls while other Participants' and Organizer media cannot be removed by that Participant. 

56. **Public Gallery browsing** — Browse separate areas for **Attendees, Public Photos, Shared Text and Shared Audio/Video**. 

57. **Gallery lightbox** — Photos can be opened individually and browsed in the Gallery rather than requiring a long full-size photo page.

58. **Public-media star ratings** — Public Participant/Organizer photos, public audio and public video support media ratings. Attendee/Check-in photos are deliberately excluded from this engagement system. 

59. **Public-media reactions** — Participants can use the Gallery reaction controls such as hearts/emoji reactions on eligible public media. 

60. **Public-media comments** — Eligible public photos/audio/video support comments and stored comment totals. 

61. **Authenticated engagement policy** — In the current Gallery policy, rating/comment/reaction actions are restricted to verified signed-in Participant/Organizer accounts to reduce anonymous/bot abuse, and upload owners must not rate their own media.

62. **Event ratings** — Participants who qualify through attendance can give an event a **1–5 rating**. 

63. **Event comments / feedback** — Rating includes event comments/feedback and remains separate from the Check-in action. 

64. **Event Enquiries** — Send a message/enquiry directly to the Organizer of a joined event. 

65. **Personal referral link** — Copy/share a Participant-specific referral link for an event when referrals are enabled. 

66. **Referral credits/rewards** — Track rewards based on eligible referred people who actually Check in, rather than rewarding simple link clicks. 

67. **Referral reward display in My Events** — Participant History can display the number of checked-in referral rewards associated with a joined event. 

68. **ADA event-entry payments** — Where an Organizer makes an event ADA-paid, Participants can use the event payment flow before attendance.

69. **ADA donations** — Events can also accept optional Participant donations independently of attendance when enabled. The RSVP module retains optional ADA entry and donation handling. 

70. **Event subscriptions / add-ons** — Participant **Subscriptions & sales** includes event-specific Audio/Video add-ons and legacy paid event resources. 

71. **Event Resources marketplace** — Browse/buy event-linked digital or premium resources separately from the general Marketplace.

72. **General Coxy Marketplace buyer** — Browse community goods and services including event merchandise, gifts, clothing, graphics, caps, souvenirs, transport, catering, venue services, training materials and digital products. 

73. **Shopping Cart** — Add Marketplace products to a cart and check out seller-by-seller so funds and shipping remain correctly assigned. 

74. **Card payments** — Buy through a seller's HTTPS hosted debit/credit-card checkout without entering raw card details into Coxy Events itself. 

75. **ADA with Coxy Wallet** — Pay Marketplace sellers in ADA using the integrated Coxy Wallet approval flow. 

76. **ADA with Lace/CIP-30** — Use Lace or another compatible Cardano browser wallet for ADA Marketplace payments. 

77. **BTC payments** — Pay sellers directly to their configured Bitcoin address and submit the transaction hash. 

78. **ETH payments** — Pay sellers directly to the configured Ethereum address and submit the transaction hash. 

79. **Shipping details** — For physical products, provide shipping name, phone, address, city and country. 

80. **My Orders** — View payment status, fulfilment status, seller/item details, shipping details, carrier and tracking link. 

81. **Cancel unpaid orders** — Cancel an unpaid Marketplace order before shipment and release reserved stock. 

82. **Participant Marketplace seller** — A verified signed-in Participant can also become a seller rather than only a buyer. 

83. **Create Marketplace listing** — Set product/service title, category, type and description. 

84. **Marketplace product images** — Add up to **8 images**, up to **15 MB each**, to a Participant's listing. 

85. **Stock management** — Set a stock quantity or leave stock unlimited for services/digital goods. 

86. **Seller payment configuration** — Select which supported payment methods a Participant seller wants to accept and set the required receiving destination/price.

87. **Participant seller shipping charges** — Enable delivery and configure applicable shipping charges for physical products. 

88. **Publish / pause / edit listing** — Manage Participant-owned Marketplace items after publication. 

89. **Delete own Marketplace listing** — Seller-owned delete controls are implemented for Participant Marketplace sellers. 

90. **Marketplace order fulfilment as seller** — Process received sales and add shipment/carrier/tracking details. 

91. **Event-scoped themes** — Participants see the Organizer-selected theme for each event across event, RSVP, Check-in, feedback and Gallery views, without being able to edit the Organizer's theme. 

92. **Coordinated Sign out** — Participant Sign out clears the Coxy Events authorization and the central Coxygen/Coxy Wallet session so another person using the same browser does not inherit the previous login. 

In short, the Participant role is now much more than **“RSVP and Check-in.”** It covers **identity/profile → event discovery → RSVP → referrals → attendance → Check-out → Cardano proof → personal journal → private/public sharing → Gallery social engagement → feedback/enquiries → attendance history → paid event resources → Marketplace buying and selling**.

## Participant — step-by-step guide to using the current features

The Participant workflow covers account/profile management, event discovery, RSVP, attendance, Cardano proof, personal journals, public/private media, Gallery engagement, referrals, payments, event resources, and Marketplace buying/selling. 

### A. Account, Signin and Profile

**1. Participant Signup**

1. Open **Participant → Signup**.
2. Complete the Coxygen/Coxy Wallet onboarding flow.
3. Enter the required identity/contact information.
4. Verify your **Primary Email** when the verification message arrives.
5. Complete Coxy Wallet creation/connectivity if required by onboarding.
6. Return to Coxy Events.
7. Your Participant account becomes available for joining events.

Where enabled, the older standalone Coxy Events account route may remain available for compatibility. 

**2. Participant Signin**

1. Open the **Participant** menu.
2. Select **Signin**.
3. Complete the Coxygen/Coxy Wallet authentication flow.
4. Enter your wallet PIN only in the Coxy Wallet authentication interface.
5. After successful authentication, Coxy Events returns you to the Participant page or event you were trying to access.
6. Coxy Events uses the authenticated identity without receiving your wallet private keys. 

**3. Use a standalone Participant account**

If your deployment still supports the compatibility account:

1. Open Participant Signin.
2. Select/use the standalone email/password option.
3. Enter the email associated with the local Coxy Events Participant account.
4. Enter the local Coxy Events password.
5. Sign in.
6. Your account continues to operate independently of the central Coxygen identity. 

**4. Link a standalone account to Coxygen**

1. Sign in to your existing standalone Participant account.
2. Open **Profile**.
3. Choose the Coxygen account-linking option.
4. Authenticate to Coxygen using the same Primary Email.
5. Review the linking information.
6. Explicitly confirm the link.
7. Coxy Events associates the existing Participant account with that central identity.
8. Simply having the same email does not automatically link the accounts. 

**5. Linked-account email 2FA**

When 2FA is required:

1. Sign in normally.
2. Coxy Events emails a six-digit verification code.
3. Open the email.
4. Enter the code on the Coxy Events verification page.
5. Complete verification within **10 minutes**.
6. If necessary, use Resend after the permitted delay.
7. Too many incorrect attempts invalidate the challenge, so request a new code if needed. 

**6. Participant Profile**

1. Sign in.
2. Open **Participant → Profile**.
3. Review your name.
4. Review your email.
5. Select/update your country.
6. Enter/update your short bio.
7. Update the other Participant-specific settings provided.
8. Save changes.
9. Standalone accounts can continue to maintain their local profile fields directly. 

**7. Verify your Primary Email**

1. Complete Signup/Profile.
2. Look for the Coxy verification email.
3. Open the verification link.
4. Allow the verification page to complete.
5. Return to Coxy Events.
6. Confirm that your account is shown as verified.
7. Use that verified identity for RSVP, participation and other protected event functions. 



# B. Find and Join Events

**8. Browse events**

1. Open **Gallery**.
2. Select **Browse events**.
3. Browse the available public event cards.
4. Open an event that interests you.
5. Use **View Event** or **Join Event** depending on what you want to do. 

**9. Search events**

1. Open Gallery → Browse events.
2. Find the Search field.
3. Enter an event title, keyword or Event ID.
4. Apply the search.
5. Review matching events.
6. Clear the search to return to all events. 

**10. Filter by category**

1. Open Gallery.
2. Select **Event categories** or the Category filter.
3. Choose the category.
4. Apply the filter.
5. Review events in that category. 

**11. Filter by country, month or year**

1. Open Gallery filters.
2. Optionally enter an Event ID.
3. Choose a country.
4. Choose a category if required.
5. Select a month.
6. Select a year.
7. Add search text if required.
8. Apply the filters.
9. Use Clear Filters when finished. 

**12. Find related events**

1. Open an event.
2. Look for **Related events**.
3. Browse events associated with the same/similar category.
4. Open the related event.
5. Join it separately if interested. 

**13. View Event**

1. Find an event in Gallery.
2. Click **View Event**.
3. Review the Organizer.
4. Review date and time.
5. Review location.
6. Review attendance format.
7. Read the description.
8. Review event photos/videos and other public information where available.
9. Select **Join Event** when ready. 

**14. Join Event / RSVP**

1. Click **Join Event** from Gallery or the Event page.
2. If signed out, complete Signup/Signin.
3. Coxy Events returns you to the original event.
4. Confirm your Participant information.
5. Select the available attendance option.
6. Complete the RSVP.
7. Your event becomes available under **Participant → My Events**. 

**15. Select in-person, online or hybrid attendance**

For a hybrid event:

1. Press **Join Event**.
2. Review the available attendance types.
3. Choose **In person** or **Online**, as allowed by that event.
4. Complete the RSVP.
5. Your chosen attendance format is associated with the RSVP. 

**16. Access a private online meeting**

1. Join an online/hybrid event.
2. Verify your Participant identity/email.
3. Complete the RSVP.
4. Open the joined event from My Events.
5. The private online-event link becomes available to eligible verified Participants.
6. Do not redistribute the private link publicly. 



# C. My Events and History

**17. My Events**

1. Sign in.
2. Open **Participant → My Events/History**.
3. Review your joined events.
4. Review RSVP status for each event.
5. Use the available actions such as:
   **View Event, Notes & Photos, Who joined, referral link, Opt out**.
6. Past attended events remain available separately. 

**18. Opt out of an event**

1. Open My Events.
2. Locate the joined event.
3. Click **Opt out**.
4. Confirm the withdrawal.
5. Your active RSVP is withdrawn.
6. Existing historical attendance is not deleted if attendance has already occurred. 

**19. See who joined**

1. Open My Events.
2. Find the event.
3. Click **Who joined**.
4. Review the Participant names that the event permits you to see.
5. Return to the event when finished. 

**20. Participant ID**

1. Open My Events.
2. Open the joined-event record.
3. Locate the displayed **Participant ID**.
4. Use it when you need to identify your event participation record.
5. Do not confuse Participant ID with an Event ID or Cardano wallet address. 

**21. Attendance History**

1. Open **Participant → My Events/History**.
2. Scroll to **Past events attended**.
3. Review your completed event records.
4. Open a historical event when required.
5. Keep the attendance history for your own participation records. 



# D. Event Check-in

**22. Normal Event Check-in**

1. Join the event beforehand.
2. On event day, sign in.
3. Open the joined event.
4. Select **Check-in** when the event window is open.
5. Enter the required event-access information.
6. Enter the venue nonce if required.
7. Capture/upload attendance evidence.
8. Capture GPS if desired/available.
9. Submit Check-in.
10. Confirm that attendance was saved. 

**23. Two-hour Check-in window**

1. Check the event's scheduled start time and timezone.
2. On the event's local date, open your joined event.
3. Normal Check-in becomes available approximately **two hours before the scheduled start**, according to the current event rules.
4. If the button is not active yet, wait until the permitted attendance window opens.
5. Do not rely solely on your device timezone; use the event's displayed local time. 

**24. Venue nonce**

1. Open the event's attendance flow.
2. Obtain the current six-digit venue nonce from the Organizer/Gatekeeper or Participant nonce display where enabled.
3. Enter the code.
4. Submit it as part of Check-in.
5. The nonce rotates periodically, so use the current value rather than an old saved code. 

**25. Optional GPS evidence**

1. During Check-in, choose **Capture GPS**.
2. Allow location access in your browser.
3. Wait for the coordinates to be captured.
4. Continue Check-in.
5. If GPS is unavailable, denied or outside the reference radius, that alone does not automatically invalidate an otherwise eligible Check-in.
6. The captured location is attendance evidence rather than an absolute gate. 

**26. Check-in attendance photo**

1. Start Check-in.
2. Take a photograph or select the requested attendance image.
3. Review it.
4. Follow the privacy/visibility option shown by the attendance form.
5. Upload.
6. Complete Check-in. 



# E. Check-in Photo Privacy

**27. Make a Check-in photo Public or Private**

1. Sign in.
2. Open the Participant attendance/photo privacy controls.
3. Find the relevant attendance record.
4. Choose:
   **Private** to keep it out of Gallery, or
   **Public** to allow it in **Gallery → Attendees**.
5. Save. 

**28. Replace your Check-in photo**

1. Open the Check-in photo/privacy manager.
2. Find the relevant event.
3. Select the replace/update-photo action.
4. Choose the new photograph.
5. Upload.
6. Confirm.
7. The attendance record remains associated with the same event. 

**29. Change Public back to Private**

1. Open your Check-in photo settings.
2. Locate the public attendance image.
3. Choose **Private/Remove from public Gallery**.
4. Save.
5. The image stops appearing in Gallery → Attendees.
6. If the Organizer has explicitly moderated/hidden an image, Participant settings cannot override that Organizer moderation decision. 



# F. Check-out

**30. Check out when leaving**

1. Open your joined/active event.
2. Select **Check-out**.
3. Complete the requested confirmation/evidence.
4. Submit.
5. Coxy Events records your leaving time.
6. Your attendance duration can then be calculated. 

**31. Missed Check-out**

If you forget to Check out:

1. Your Check-in record remains.
2. Where the event is configured for automatic closing, Coxy Events can finalize the attendance session at the event deadline.
3. Review your attendance history later.
4. Contact the Organizer if a correction is required. 

**32. Gatekeeper-assisted Check-in**

If you cannot use your own suitable device:

1. Tell the Gatekeeper the verified email used for your RSVP.
2. The Gatekeeper opens Gate Mode.
3. They confirm your eligibility.
4. They enter the event nonce.
5. They capture the required attendance photo.
6. GPS may be captured when available.
7. The Gatekeeper submits Check-in.
8. The attendance record remains associated with you rather than becoming the Gatekeeper's attendance. 



# G. Cardano / Onchain Attendance

**33. Onchain Check-in**

1. Join the event.
2. Wait until the attendance window is open.
3. Open **Onchain Check-in**.
4. Complete the attendance evidence requested by Coxy Events.
5. Coxy Events saves the attendance/evidence first.
6. The Coxy Wallet signing interface opens.
7. Review the transaction.
8. Enter your PIN only inside Coxy Wallet.
9. Approve/sign.
10. Submit the Cardano transaction.
11. Confirm the resulting transaction/proof. 

**34. Mint two Clock-in Proof Tokens**

During the current Preprod proof flow:

1. Complete Onchain Check-in.
2. Open the wallet signing request.
3. Review the proof-token transaction.
4. Approve it.
5. The transaction can mint exactly **2 Clock-in Proof Tokens** into your Participant wallet.
6. Retain the transaction hash as blockchain evidence. 

**35. Onchain Check-out**

1. When leaving the event, open **Onchain Check-out**.
2. Complete the normal attendance Check-out requirements.
3. Coxy Events records the attendance end time.
4. Open Coxy Wallet when prompted.
5. Review the transaction.
6. Enter your wallet PIN.
7. Sign and submit.
8. The transaction provides the wallet-signed Check-out proof. 

**36. Mint two Clock-out Proof Tokens**

1. Complete the Onchain Check-out flow.
2. Approve the requested wallet transaction.
3. The current Preprod flow can mint exactly **2 Clock-out Proof Tokens**.
4. Verify the result in the wallet/transaction explorer as appropriate. 

**37. Attendance NFT**

The Attendance NFT is a separate Cardano path:

1. Complete eligible event attendance.
2. Open the Attendance NFT feature when offered.
3. Review the event/attendance NFT information.
4. Open Coxy Wallet.
5. Approve the required transaction.
6. Complete minting.
7. Do not confuse the Attendance NFT with the newer Clock-in/Clock-out Proof Tokens; they are separate features. 

**38. Coxy Contest integration**

1. Participate in an event using the eligible Onchain transaction workflow.
2. Successfully complete the unique attendance transaction.
3. If an eligible Coxy Contest round is active, the transaction may qualify for the normal Contest transaction points.
4. Open the Coxy Contest area to review applicable contest activity. 

**39. Protect your wallet secrets**

When using any Event/Cardano feature:

1. Enter your PIN only in Coxy Wallet.
2. Never enter your mnemonic/seed phrase into Coxy Events.
3. Never send your private keys to an Organizer.
4. Review a transaction before approving it.
5. Coxy Events itself should not receive your seed phrase, mnemonic or private keys. 



# H. Event Journal and Personal Media

**40. Event Notes / Journal**

1. Open **Participant → Event Notes, Photos, Audio & Video/Journal**.
2. Select the event.
3. Enter your personal notes.
4. Save.
5. Return later to update or review them.
6. Personal event notes remain separate from public social posts. 

**41. Upload Event Photos**

1. Open Participant Journal.
2. Select the event.
3. Choose the Photo area.
4. Select an event-memory photo.
5. Choose the available visibility option.
6. Add the requested description/caption where available.
7. Upload. 

**42. Publish a Public Participant Photo**

1. Upload an event-memory photograph.
2. Select **Public**.
3. Confirm the event.
4. Upload/save.
5. The photograph appears in **Gallery → Public** when allowed.
6. This is separate from Check-in attendance evidence. 

**43. Keep an Event Photo Private**

1. Open the Participant Journal photo uploader.
2. Select your photograph.
3. Choose **Private**.
4. Upload.
5. The photo remains in your private Participant event-memory area and does not appear in the public Gallery. 

**44. Update your own Public Photo**

1. Sign in.
2. Open Gallery → Public.
3. Find a photograph you uploaded.
4. Select **Update**.
5. Choose the replacement image.
6. Upload.
7. The same media record, Event ID and uploader identity are retained. 

**45. Remove your Public Photo**

1. Open Gallery → Public.
2. Find your own photo.
3. Select **Remove from Public**.
4. Confirm.
5. The image disappears from the Coxy Events public feed.
6. You cannot remove another Participant's or Organizer's content because ownership is enforced server-side. 



# I. Shared Text and Private Information

**46. Shared Text**

1. Open **Participant → Shared Info** or the applicable publishing page.
2. Select the event.
3. Enter the text.
4. Choose **Private** or **Public**.
5. Submit.
6. Public text appears in **Gallery → Shared Text** and identifies the Participant who shared it.
7. Private text remains outside the public feed. 

**47. Private Shared Information**

1. Open **Participant → Shared Info**.
2. Select the private-sharing function.
3. Enter the recipient where required.
4. Select the event if applicable.
5. Add a title/message.
6. Attach supported private information if necessary.
7. Send.
8. The information does not automatically become public Gallery content. 

**48. Received / Sent Shared Information**

1. Open Participant Shared Info.
2. Choose **Received** to review information others have shared with you.
3. Choose **Sent** to review information you previously shared.
4. Open the required item.
5. Keep public publishing and private sharing separate. 



# J. Participant Audio and Video

**49. Publish Public Audio**

1. Open Participant Journal/Shared Audio.
2. Select the event.
3. Record/select the audio file.
4. Choose **Public**.
5. Confirm the Organizer permits Participant Public Audio for that event.
6. Upload.
7. The clip appears in **Gallery → Shared Audio/Video**. 

**50. Keep Audio Private**

1. Select the audio.
2. Choose **Private**.
3. Upload.
4. The audio remains in your private Participant area rather than Gallery. 

**51. Publish Public Video**

1. Open the Participant Video uploader.
2. Choose the event.
3. Select the video.
4. Choose **Public**.
5. Ensure Public Video is permitted by that event's Organizer.
6. Upload.
7. The video appears in **Gallery → Shared Audio/Video** when active. 

**52. Keep Video Private**

1. Select the event and video.
2. Choose **Private**.
3. Upload.
4. It remains private and does not enter the public Shared Audio/Video feed. 

**53. Large Participant media uploads**

Current established limits include:

1. Keep audio/video files within **120 MB**.
2. Keep audio within the current **15-minute** limit.
3. Keep video within the current **5-minute** limit.
4. Follow the video dimensions/aspect requirements shown by the uploader.
5. Upload.
6. Correct the file if the uploader reports that a limit has been exceeded. 

**54. Organizer restrictions on Public Posts**

If Public Text/Audio/Video is unavailable:

1. Check that you selected the correct event.
2. The Organizer may have disabled that public-content type.
3. Choose **Private** if you still need to save the content for yourself.
4. Contact the Organizer if you believe public posting should be enabled.
5. Do not attempt to bypass the event's public-post configuration. 

**55. Remove your Public Audio/Video**

1. Open Gallery → Shared Audio/Video.
2. Find media that you uploaded.
3. Select **Remove from Public**.
4. Confirm.
5. It disappears from the public feed.
6. You cannot remove Organizer content or another Participant's media. 



# K. Gallery

**56. Browse the Public Gallery**

Open **Gallery** and choose one of the main public areas:

1. **Attendees** — public attendance photos.
2. **Public** — Participant and Organizer event photographs.
3. **Shared Text** — public Participant posts.
4. **Shared Audio/Video** — public Participant audio/video. 

**57. Use the Gallery lightbox**

1. Find a photograph.
2. Click/tap it.
3. The image opens individually.
4. Use the previous/next navigation where available.
5. On supported mobile views, swipe through the media.
6. Close the lightbox when finished. 



# L. Ratings, Reactions and Comments

**58. Rate Public Media**

1. Sign in with a verified Participant account.
2. Open an eligible Public photo/audio/video.
3. Choose the star rating.
4. Submit.
5. Your rating contributes to the public media rating.
6. Attendee/Check-in photographs are intentionally excluded from this media-rating system. 

**59. React to Public Media**

1. Sign in.
2. Open an eligible media card.
3. Choose one of the reaction buttons, such as ❤️, 👍, 😂 or 🔥 where displayed.
4. Your reaction is recorded.
5. Change the selected reaction if the interface allows it. 

**60. Comment on Public Media**

1. Sign in.
2. Open an eligible public photo/audio/video.
3. Open **Comments**.
4. Enter your comment.
5. Submit.
6. The media card/comment page updates its comment total. 

**61. Authenticated engagement policy**

To rate/react/comment:

1. Sign in as a verified Participant or Organizer.
2. Use only your authenticated account.
3. Anonymous visitors can browse but cannot submit these engagement actions.
4. Do not rate/react to media you uploaded yourself where owner restrictions apply.
5. Upload owners can still participate in conversation/comments where permitted. 



# M. Rate the Event and Contact the Organizer

**62. Rate an Event**

1. Attend the event.
2. Open the Participant rating/feedback area.
3. Select the eligible attended event.
4. Choose a rating from **1 to 5**.
5. Add comments if desired.
6. Save your rating. 

**63. Event comments / feedback**

1. Open the Rate Event page.
2. Select the attended event.
3. Choose the rating.
4. Enter constructive feedback/comments.
5. Submit.
6. Event feedback remains separate from the Check-in process. 

**64. Send an Event Enquiry**

1. Open your joined event.
2. Select **Enquiry**.
3. Enter your message/question.
4. Submit it.
5. The enquiry is sent to the owning Organizer.
6. Use it for questions about event arrangements rather than public Gallery comments. 



# N. Referrals

**65. Get your personal referral link**

1. Join an event whose Organizer enabled referrals.
2. Open **My Events**.
3. Find the event.
4. Select **Copy referral link**.
5. Share the link with people you want to invite.
6. Each referral link is associated with your Participant/event identity. 

**66. Earn referral credits/rewards**

1. Share your referral link.
2. The referred person uses the link.
3. They complete the required event participation flow.
4. The reward normally depends on the referred person actually qualifying/checking in rather than merely clicking your URL.
5. Coxy Events records the qualifying referral. 

**67. Check referral rewards in My Events**

1. Open Participant History/My Events.
2. Find the relevant event.
3. Review the referral/reward indicator.
4. Check how many referred Participants satisfied the event's qualifying attendance requirements. 



# O. Event Payments and Donations

**68. Pay an ADA event-entry fee**

When an Organizer makes an event paid:

1. Join the event.
2. Open the event payment flow.
3. Review the ADA amount.
4. Confirm the receiving destination.
5. Open Coxy Wallet.
6. Review the transaction.
7. Enter your PIN in Coxy Wallet.
8. Sign/submit.
9. Allow Coxy Events to record the transaction/payment state.
10. Continue with attendance when eligible. 

**69. Make an ADA donation**

1. Open an event that has donations enabled.
2. Select **Donate**.
3. Enter/select the ADA amount.
4. Open Coxy Wallet.
5. Review the Organizer receiving address and amount.
6. Approve/sign the transaction.
7. Submit.
8. Donation remains separate from any mandatory entry fee. 



# P. Event Subscriptions and Premium Resources

**70. Event subscriptions / add-ons**

1. Open **Participant → Subscriptions & sales**.
2. Select the event.
3. Review available Audio/Video add-ons or other event-specific subscriptions.
4. Choose the required add-on.
5. Review the ADA price.
6. Pay through the supported event payment flow.
7. Return to the content area after successful access is recorded. 

**71. Buy an Event Resource**

1. Open **Event Resources for Sale**.
2. Search by resource name or Event ID.
3. Open the resource.
4. Review its description and price.
5. Purchase using the available event-resource payment process.
6. After successful payment, access the protected notes/document/audio/link or other digital content.
7. Event Resources remain separate from the general Coxy Marketplace. 



# Q. General Coxy Marketplace — Buyer

**72. Browse Marketplace**

1. Open **Gallery → Marketplace**.
2. Browse the available community listings.
3. Search/filter if needed.
4. Listings can include event merchandise, gifts, clothing, graphics, caps, souvenirs, transport, catering, venue services, training material and digital products.
5. Open a listing to see its full information. 

**73. Add items to Shopping Cart**

1. Open the product.
2. Select the desired quantity/options.
3. Click **Add to Cart**.
4. Continue shopping if desired.
5. Open Cart.
6. Review products by seller.
7. Checkout is handled seller-by-seller so payment and shipping stay associated with the correct seller. 

**74. Pay by debit/credit card**

1. Choose a listing that supports card payment.
2. Start Checkout.
3. Select the card/hosted payment option.
4. Coxy Events redirects/opens the seller's configured HTTPS payment-provider checkout.
5. Enter card information only on the payment provider's secure page.
6. Complete payment.
7. Return to Coxy Events/order status.
8. Coxy Events itself should not collect your raw card number. 

**75. Pay ADA with Coxy Wallet**

1. Start Marketplace checkout.
2. Choose **ADA / Coxy Wallet**.
3. Review seller and total amount.
4. Open the Coxy Wallet approval interface.
5. Review outputs.
6. Enter your PIN.
7. Approve/sign.
8. Submit.
9. Wait for the order/payment status to update. 

**76. Pay ADA using Lace/CIP-30**

1. Open/unlock Lace or another compatible Cardano browser wallet.
2. Start Marketplace checkout.
3. Choose **ADA / CIP-30 wallet**.
4. Select/connect the wallet.
5. Review the transaction in the wallet extension.
6. Approve/sign.
7. Submit.
8. Return to the order and confirm payment status. 

**77. Pay with BTC**

1. Choose BTC if the seller enabled it.
2. Copy/review the seller's Bitcoin address.
3. Send the required BTC from your wallet.
4. Copy the resulting transaction hash.
5. Return to Coxy Events.
6. Submit the transaction hash as payment evidence.
7. Wait for seller/system confirmation. 

**78. Pay with ETH**

1. Choose ETH.
2. Review the seller's Ethereum address.
3. Send the required ETH.
4. Copy the transaction hash.
5. Submit the hash through the Marketplace order.
6. Wait for payment verification. 

**79. Enter shipping details**

For a physical item:

1. Open Checkout.
2. Enter your shipping name.
3. Enter phone number.
4. Enter street/delivery address.
5. Enter city.
6. Select country.
7. Review any shipping charge.
8. Submit the order. 

**80. My Orders**

1. Open Marketplace → **My Orders**.
2. Select an order.
3. Review:

   * Item
   * Seller
   * Payment status
   * Fulfilment status
   * Shipping details
   * Carrier
   * Tracking information
4. Follow the tracking link where available.
5. Keep the order page for transaction/fulfilment history. 

**81. Cancel an unpaid order**

1. Open My Orders.
2. Find an order that is still unpaid and eligible for cancellation.
3. Choose **Cancel**.
4. Confirm.
5. The order is cancelled.
6. Reserved stock can be released.
7. Paid/shipped orders must follow the seller's applicable fulfilment/refund process rather than the unpaid-order cancel action. 



# R. Participant Marketplace — Seller

**82. Become a Marketplace seller**

1. Sign in with a verified Participant account.
2. Open **Participant → Market** or **Sell an item**.
3. Complete any required seller/payment settings.
4. Open the listing form.
5. Create your first product/service.
6. Participant accounts can therefore act as both buyers and sellers. 

**83. Create a Marketplace listing**

1. Open **Sell on Coxy Marketplace**.
2. Enter the product/service title.
3. Choose a category.
4. Choose the type, such as physical/digital/service where supported.
5. Enter the description.
6. Configure pricing.
7. Add images.
8. Configure stock.
9. Select payment methods.
10. Configure shipping if necessary.
11. Publish. 

**84. Upload Marketplace product images**

1. Open the listing form.
2. Select product images.
3. Add up to **8 images**.
4. Keep each image within **15 MB**.
5. Review them.
6. Save/publish the listing. 

**85. Manage stock**

1. Open your listing.
2. Enter the available stock quantity for a limited physical product.
3. For an unlimited service/digital item, use the available unlimited/no-stock-limit option.
4. Save.
5. Update the quantity as sales occur or inventory changes. 

**86. Configure seller payment methods**

1. Open seller/listing payment settings.
2. Enable only payment methods you can actually receive.
3. Configure the appropriate receiving destination/provider.
4. Set the required price for the method.
5. Available integrations may include:

   * Hosted card payment
   * ADA/Coxy Wallet
   * ADA/CIP-30
   * BTC
   * ETH
6. Save.
7. Test the receiving configuration before depending on it for real sales. 

**87. Configure shipping charges**

1. Edit a physical-product listing.
2. Enable delivery/shipping.
3. Enter the applicable shipping charge.
4. Add any required shipping information.
5. Save.
6. Buyers will see the applicable delivery amount during checkout. 

**88. Publish, pause or edit a listing**

1. Open **My Shop**.
2. Find your listing.
3. Choose **Edit** to change its details.
4. Save changes.
5. Use **Pause/Deactivate** when temporarily unavailable.
6. Use **Reactivate/Publish** when ready to sell again. 

**89. Delete your Marketplace listing**

1. Open My Shop.
2. Find your own listing.
3. Choose **Delete**.
4. Confirm.
5. The listing is removed according to the Marketplace rules.
6. You can only delete listings owned by your Participant seller account. 

**90. Fulfil Marketplace orders as a seller**

1. Open seller Marketplace orders.
2. Select a customer's order.
3. Review payment status.
4. Confirm/process the order.
5. For a physical product, prepare shipment.
6. Mark it as shipped.
7. Add carrier information.
8. Add the tracking number/link.
9. Mark the order delivered/completed when appropriate. 



# S. Event appearance and Sign out

**91. Event-scoped themes**

Participants do not configure event themes.

1. Open an event.
2. Coxy Events automatically uses the theme selected by its Organizer.
3. The theme can continue through Event, RSVP, Check-in, feedback and Gallery views.
4. Opening another event can show that event's own theme.
5. Participants cannot edit the Organizer's theme. 

**92. Sign out safely**

1. Open the **Participant** menu.
2. Choose **Sign out**.
3. Coxy Events clears the Participant authorization/session.
4. The coordinated logout also clears the central Coxygen/Coxy Wallet browser session.
5. Return to the signed-out Coxy Events state.
6. This prevents another person using the same browser from inheriting your Participant/Coxy Wallet session. 

The practical Participant journey is therefore:

**Signup/Signin → Verify Profile → Browse Events → Join/RSVP → Share Referral → Check in → Optional Onchain Proof → Participate → Journal/Photos/Audio/Video → Check out → Rate Event → Review History → Use Gallery → Buy Event Resources/Marketplace Items → Optionally Sell in Marketplace → Sign out.**
