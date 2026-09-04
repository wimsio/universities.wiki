
<img  alt="image" src="https://github.com/user-attachments/assets/6c17c23a-5972-4545-aee9-eae8d2f143ef" />


**Coxy Events Gallery feature**

“Gallery” as the public discovery/media area plus the public tools exposed through the Gallery menu; the Marketplace itself remains a separate commerce module linked from Gallery.

1. **Public Coxy Events Gallery hub** — A public-facing archive for discovering events, attendees and approved event media without requiring people to enter the Organizer or Participant dashboards. The Gallery deliberately separates attendance evidence from participant-published event memories. 

2. **Event Categories** — Browse events through their assigned categories from the Gallery menu. The current Gallery navigation exposes **Event categories** and **Browse events** as separate entry points. 

3. **Browse Events** — Displays public event cards across organizers and countries. 

4. **Event-card information** — Public cards can show category, Attendees, Joined count, title, Event ID, Organizer, date, time and location. 

5. **Join Event directly from Gallery** — Public event cards can expose **Join Event | View Event | Filter gallery**. Join Event enters the existing Coxy Events onboarding/RSVP flow. 

6. **Authentication return after Join Event** — A logged-out visitor who chooses Join Event can authenticate/create their account and return to the intended event rather than losing the Event ID. 

7. **View Event** — Opens the complete public Event page from a Gallery event card.

8. **Filter Gallery from an Event** — An event card can immediately scope the Gallery to media associated with that specific Event ID. 

9. **Joined vs Attendees distinction** — Before an event ends, Joined represents confirmed RSVPs while Attendees represents people in the public Attendees archive. After completion, the historical public card can use the final public Attendee count as Joined. 

10. **Event ID filtering** — Filter Gallery content to one exact event. 

11. **Country filtering** — Filter events/media by country. 

12. **Category filtering** — Restrict results to a particular event category. 

13. **Month filtering** — Browse Gallery archives by month. 

14. **Year filtering** — Browse historical event media by year. 

15. **Search displayed results** — Search across names and Gallery content. Current filter UI also describes search across public text, links and file names. 

16. **Apply / Clear filters** — Dedicated controls allow a user to apply the selected filters or reset the Gallery to the broader public archive. 

17. **Attendees Gallery** — A dedicated Gallery section for consented public attendance/Check-in evidence. It remains separate from ordinary event photographs. 

18. **Attendance privacy** — A Check-in image appears publicly only according to its visibility/consent state; private attendance evidence is not automatically exposed. 

19. **Organizer-added attendees** — Attendees who were not captured through the normal Check-in flow can still appear in the public Attendees archive when explicitly added by the Organizer. 

20. **People rather than photo-count semantics** — The public Attendees statistic represents people, so a group photograph can legitimately represent multiple attendees rather than being counted as one person.

21. **Compact Attendee grid** — The attendee viewer was upgraded to a compact **four-column desktop layout** instead of showing oversized sequential photographs. 

22. **Attendee lightbox** — Clicking an attendee photograph opens it individually rather than forcing users to inspect the entire image list at once.

23. **Previous / Next attendee browsing** — The lightbox supports Previous/Next navigation. 

24. **Keyboard attendee browsing** — Left/right keyboard navigation is supported. 

25. **Touch/swipe attendee browsing** — Mobile users can swipe between attendee images. 

26. **Public Photos** — A dedicated **Public** feed displays ordinary event memories rather than Check-in evidence. 

27. **Participant public photos** — Participants can publish approved event-memory photographs into Gallery → Public.

28. **Organizer public photos in the same Public feed** — Gallery → Public combines Participant-uploaded public event photos with Organizer bulk event photographs. 

29. **Clear source badges** — Organizer photographs are marked **Added by Organizer**, while Participant photographs retain Participant identity/source information. 

30. **Participant uploader name** — Participant public-photo cards show the uploader's resolved full name, and the lightbox caption can also identify the uploader. 

31. **Participant badge** — Participant photos are visually distinguished from Organizer Event Photos and Organizer-added attendees. 

32. **No Participant email exposure** — Public photo metadata intentionally avoids publishing the Participant's email address. 

33. **Search by uploader** — The resolved Participant uploader name is included in Gallery search. 

34. **Owner-only photo Update** — When a signed-in Participant owns a public photo, they can replace that image while preserving the same media record, Event ID and uploader ownership. 

35. **Owner-only Remove from Public** — A Participant can remove their own public photo without receiving control over another Participant's or Organizer's media. Ownership is enforced server-side, not merely by hiding buttons. 

36. **Separate Organizer Event Photos area** — Organizer bulk photographs also remain accessible in a dedicated **Event Photos** Gallery area rather than existing only inside the combined Public feed. 

37. **Event Photos grouping** — Organizer Event Photos can be grouped by Event ID, event title, Organizer/organization and event country. 

38. **Published-content gating** — Only active media belonging to an eligible published/non-deactivated event with its Public Gallery enabled is returned publicly. 

39. **Other Photos lightbox on public Event pages** — Organizer event photographs displayed under **B. Other Photos** have their own browsing collection separate from Attendee photos. 

40. **Accessible Other Photos controls** — Click, Enter or Space can open the lightbox; Previous/Next, arrow keys, Escape and mobile swipe are supported. 

41. **Shared Text Gallery** — Public Participant posts can contain event-scoped text and are displayed in the Gallery's Shared Text feed. 

42. **Links/files in Shared Text** — Shared Text can carry useful event information, links and supported files rather than being restricted to a short plain caption. 

43. **Shared Audio** — Public Participant audio can appear in the Shared Audio/Video Gallery feed when the event allows public audio. 

44. **Shared Video** — Participant public video can appear alongside Shared Audio and identifies the person who shared it. 

45. **Participant-owned clip removal** — Signed-in Participants can remove their own public Shared Audio/Video, but cannot remove other Participants' clips or Organizer content. 

46. **Public Organizer Event Videos** — Gallery has a separate **Public Event Videos** section for video uploaded by Event Organizers. These videos are separate from Attendee Check-in evidence and Participant Shared Audio/Video. V5.78 confirms Gallery visibility controls plus country, search, month and year filtering for these videos. 

47. **Native video playback** — Public Organizer videos are playable directly from Gallery video cards.

48. **Public-media 1–5 star ratings** — Public Participant/Organizer photos, public audio and public video have the Gallery engagement-rating system. The engagement tables deliberately exclude Attendee/Check-in photographs. 

49. **Average-star display** — Eligible media cards show the accumulated/average public star score while keeping the Gallery card compact.

50. **Emoji/reaction system** — Eligible public photos/audio/video can receive the compact reaction row such as hearts/likes/emojis. The data model keeps one current reaction per viewer per media item. 

51. **Comments on public media** — Public photos, audio and video support comments. Comment records preserve author identity, body, active status and timestamps. 

52. **Comment totals on cards** — Gallery cards show the total number of comments without expanding the complete discussion inside every card.

53. **Dedicated comments view** — Clicking the comment total opens the separate comments view/browser tab for that photo, video or audio item, keeping the main Gallery uncluttered.

54. **Authenticated engagement** — The current anti-bot policy requires a **verified, signed-in Participant or Organizer** before a user can submit stars, reactions or comments. Anonymous Gallery browsing remains possible, but anonymous engagement is not.

55. **No self-rating of uploaded media** — A Participant or Organizer who uploaded the photo/audio/video cannot rate their own post.

56. **Attendee photos excluded from social reactions** — The ratings/reactions/comments database is explicitly scoped to ordinary public Participant/Organizer photos, audio and video—not Check-in/Attendee evidence. 

57. **Mobile one-column Public media layout** — On narrow phones below the current small-screen breakpoint, Public photo/media cards collapse to a single column instead of squeezing two cards side by side.

58. **Centered engagement controls on mobile** — Stars and the compact emoji/reaction line are centered under the media card so the mobile layout remains clean.

59. **Organizer control over Participant publishing** — An Organizer can independently permit/disable new public Participant Text, Audio or Video submissions for their own event. Existing private content remains separate. 

60. **Organizer Gallery enable/disable** — An Organizer can disable the complete public Gallery for one event. When disabled, that event's public attendee/media material is removed from normal public Gallery exposure. 

61. **Gallery statistics** — The Gallery inherits the Coxy Events summary header showing platform totals such as Total Events, Total Attendees/Participants and Total Countries.

62. **Cross-country public archive** — Gallery is designed as a cross-event, cross-country archive rather than being restricted to one Organizer.

63. **Event-specific themes** — Event-related Gallery views can retain the Organizer-selected theme for that event while not changing themes for unrelated events.

64. **Legacy/external IPFS browsing entry** — Gallery navigation has historically exposed an **External IPFS browse** option for externally referenced content.  Newer Coxy Events photo/video uploads do not need to depend on that legacy storage route.

65. **Marketplace shortcut** — Gallery navigation links directly to **Marketplace**, where users can browse community goods, services and digital products. 

66. **Community Search shortcut** — The Gallery navigation includes a **Community search** entry alongside its media/event discovery tools. 

67. **Commercial advertising positions** — Gallery inherits the platform's commercial advertising system. Desktop layouts can display rotating image/GIF adverts in the side rails. 

68. **Mobile Commercials section** — On mobile, where the left/right rails cannot reasonably remain beside the content, the adverts are stacked near the bottom under the **Commercials** heading.

69. **Responsive navigation** — Gallery navigation works across desktop and mobile rather than depending only on desktop hover behavior; the later navigation state preserved desktop hover/mobile click operation. 

70. **Failure-resistant Gallery loading** — A slow/broken media endpoint should not freeze the whole Gallery. Gallery reads have timeout protection and use `Promise.allSettled()` so available sections can render independently. 

71. **Concurrent startup loading** — Categories, events and media feeds can start concurrently instead of blocking each other sequentially. 

72. **Lazy/public-media friendly browsing** — The Gallery architecture includes lazy image presentation, paged public browsing and fullscreen media viewing so larger archives remain practical as event content grows. 

**event discovery + public attendance archive + Participant/Organizer photo archive + public text/audio/video publishing + Organizer Event Videos + social engagement + comments + filtering/search + Marketplace/community discovery + commercial advertising**


## Gallery — step-by-step guide to using the current features

The uploaded paste is the **Participant** feature inventory rather than the Gallery inventory, so the instructions below follow the current Gallery functionality we already identified instead of treating Participant-only functions as Gallery features. 

The Gallery is primarily the **public discovery, event archive and public-media area** of Coxy Events. Its main areas include **Attendees, Public Photos, Shared Text and Shared Audio/Video**, with additional access to event discovery, Organizer Event Photos/Videos, Marketplace and community search. 

# A. Open and Navigate the Gallery

### 1. Open the Public Gallery

1. Open Coxy Events.
2. Select **Gallery** from the top navigation.
3. The Gallery can be browsed without signing into an Organizer or Participant account.
4. Use the Gallery menu to move between events, attendees and public media.
5. Sign in only when you need an authenticated action such as joining an event, commenting, reacting or rating eligible public media.

The Gallery is designed as the public event/archive side of Coxy Events. 

### 2. Use the Gallery menu

Open **Gallery** to access options such as:

1. **Event categories**
2. **Browse events**
3. **Attendees**
4. **Public**
5. **Shared Text**
6. **Shared Audio/Video**
7. **External IPFS browse**
8. **Marketplace**
9. **Community search**

Select the required option to move directly to that Gallery area. 

# B. Event Discovery

### 3. Browse Events

1. Open **Gallery → Browse events**.
2. Review the available public event cards.
3. Each card can display information such as:

   * Category
   * Attendees
   * Joined
   * Event title
   * Event ID
   * Organizer
   * Date
   * Time
   * Location
4. Select an event to see more information. 

### 4. Browse Event Categories

1. Open **Gallery → Event categories**.
2. Review the available categories.
3. Select a category.
4. Gallery filters the event discovery area to events associated with that category.
5. Select another category or return to Browse Events to see everything.

### 5. Search for an Event

1. Open **Browse events**.
2. Locate the search field.
3. Enter:

   * Event name,
   * Event ID,
   * Organizer-related text, or
   * another supported search term.
4. Apply the search.
5. Review the matching results.
6. Clear the search to return to the complete event list. 

### 6. Filter by Event ID

1. Open Gallery filters.
2. Enter the exact Event ID, for example:
   `EVT-XXXXXXXXXX`
3. Apply the filter.
4. Gallery displays content belonging to that event.
5. Clear the Event ID when you want to return to all events.

### 7. Filter by Country

1. Open Gallery filters.
2. Choose the required country.
3. Apply.
4. Gallery displays events/public content associated with that country.
5. Combine this with other filters if necessary.

### 8. Filter by Category

1. Open Gallery filters.
2. Select the category.
3. Apply.
4. Review events/media matching that category.

### 9. Filter by Month

1. Open Gallery filters.
2. Select the required month.
3. Apply.
4. Gallery limits the archive to content matching that month.

### 10. Filter by Year

1. Select the required year.
2. Apply the Gallery filter.
3. Browse historical events and media from that year.

Month/year filtering was added to Public Photos and also applies to Attendees/Event Photos where supported. 

### 11. Combine Gallery filters

For a precise search you can combine:

1. Event ID
2. Country
3. Category
4. Month
5. Year
6. Search text

Then press **Apply/Search**.

Use **Clear filters** to return to the complete Gallery.

### 12. Find Related Events

1. Open an event.
2. Look for its related-event area where available.
3. Browse events associated with a similar category.
4. Select another event.
5. Use **View Event** or **Join Event** as appropriate.



# C. Public Event Cards

### 13. View an Event

1. Find the event in Gallery.
2. Click **View Event**.
3. Review:

   * Title
   * Organizer
   * Event ID
   * Date
   * Time
   * Location
   * Description
   * Attendance format
   * Going/join information
   * Public event media
4. Use the event page controls to continue.

### 14. Join an Event from Gallery

1. Find the event card.
2. Click **Join Event**.
3. If already authenticated, continue to the RSVP flow.
4. If logged out, Coxy Events sends you through Signup/Signin.
5. The Event ID and return destination are preserved.
6. After authentication, continue with the intended RSVP.

The Gallery event-card add-on preserves the sequence **Join Event | View Event | Filter gallery**. 

### 15. Filter Gallery to one Event

1. Find an event card.
2. Click **Filter gallery**.
3. Gallery automatically applies that Event ID.
4. Browse Attendees/photos/media related to that event.
5. Clear the filter when finished.

### 16. Understand Joined and Attendees

Before an event ends:

* **Joined** means confirmed RSVPs.
* **Attendees** means people represented in the public Attendees Gallery.

After a completed event, the historical public card can use the final public attendee count to represent the completed participation record. 



# D. Attendees Gallery

### 17. Open Attendees

1. Open **Gallery → Attendees**.
2. Browse public attendance records.
3. Use Event ID/country/category/date filters to narrow the list.
4. Only attendance evidence permitted for public display should appear.

### 18. Understand Attendee privacy

An attendance photograph is not automatically public simply because someone checked in.

1. Participant completes Check-in.
2. The attendance image follows its visibility setting.
3. A Public image can appear under **Gallery → Attendees**.
4. A Private image remains out of the Gallery.
5. Organizer moderation can additionally hide inappropriate content. 

### 19. View Organizer-added attendees

Organizers can manually add attendees who were not captured through the normal Participant Check-in flow.

1. Open Gallery → Attendees.
2. Find the relevant event.
3. Organizer-added people appear with an appropriate indicator such as **Added by Organizer**.
4. Their active/public status determines whether they remain visible. 

### 20. Understand Attendee counts

The Attendees count represents **people**, not merely image files.

Therefore:

1. One individual photograph normally represents one attendee.
2. An Organizer-approved group photograph can represent multiple people.
3. The event's public attendee total should reflect actual attendees rather than simply counting photographs.

### 21. Use the compact Attendee grid

On desktop:

1. Open Attendees.
2. Photos are displayed in a compact multi-column layout.
3. The established desktop layout uses **four columns**.
4. This avoids an excessively long page of large photographs. 

### 22. Open an Attendee lightbox

1. Click an attendee photograph.
2. The image opens in the Gallery lightbox.
3. Review the photograph and information individually.
4. Close the viewer to return to the grid.

### 23. Browse Previous/Next Attendees

While the lightbox is open:

1. Click **Previous** to view the previous attendee.
2. Click **Next** to view the next attendee.
3. Continue without closing the lightbox for every photograph. 

### 24. Use keyboard navigation

On desktop:

1. Open an attendee photograph.
2. Use the **Left Arrow** for Previous.
3. Use the **Right Arrow** for Next.
4. Use the close/Escape control where available.

### 25. Swipe on mobile

1. Open an attendee photograph on a phone/tablet.
2. Swipe left/right to browse the collection.
3. Close the lightbox when finished.

Touch swipe support is part of the attendee viewer. 



# E. Gallery → Public Photos

### 26. Open Public Photos

1. Select **Gallery → Public**.
2. Browse ordinary event-memory photographs.
3. These are separate from attendance/Check-in evidence.
4. Use filters to narrow the feed.

### 27. View Participant Public Photos

Participants can publish event-memory photographs.

1. Open Gallery → Public.
2. Participant public images are displayed as Public Photos.
3. Open the image/card for its information.
4. The uploader identity can be shown with the public item.

### 28. View Organizer Public Photos

Organizer Event Photos are also included in the combined Public feed.

Gallery → Public therefore combines:

1. Participant public event memories.
2. Organizer event photographs.

Organizer content is marked **Added by Organizer**. 

### 29. Identify who uploaded a photograph

Look at the media card.

It can identify whether the photograph came from:

* A Participant, or
* The Event Organizer.

This keeps Participant-generated memories distinct from official Organizer event documentation.

### 30. Search Public Photos

1. Open Gallery → Public.
2. Enter text in the Search field.
3. Search can use available photo/event/uploader information.
4. Combine Search with Event ID, Country, Category, Month and Year.

### 31. Participant owner Update

If you are the signed-in Participant who uploaded a photograph:

1. Locate your photo.
2. Click **Update**.
3. Select the replacement image.
4. Upload it.
5. The Event ID and uploader ownership remain connected to the same media record. 

### 32. Participant owner Remove from Public

If the photograph belongs to you:

1. Click **Remove from Public**.
2. Confirm.
3. The media record is deactivated from the Gallery.
4. You cannot remove another Participant's or an Organizer's content.

Ownership is enforced by the server rather than relying only on the visible button. 



# F. Organizer Event Photos

### 33. Open Event Photos

1. Open the Gallery menu.
2. Select the Organizer **Event Photos** area where exposed.
3. Browse Organizer-uploaded event documentation separately from attendee evidence.

Organizer Event Photos remain a distinct feed even though they are also included in Gallery → Public. 

### 34. Browse Event Photos by event

Organizer photos can be associated/grouped using:

1. Event ID
2. Event title
3. Organizer/organization
4. Event country

Use the available Gallery filters to narrow them. 

### 35. View Other Photos on the Event page

1. Open **View Event**.
2. Scroll to the public event photo area.
3. The page separates:

   * **Attendees**
   * **B. Other Photos**
4. Other Photos are Organizer-uploaded event photographs rather than Check-in evidence. 

### 36. Browse Other Photos with lightbox

1. Click an image under **B. Other Photos**.
2. It opens in its own lightbox collection.
3. Use Previous/Next.
4. Use keyboard arrows on desktop.
5. Use swipe gestures on mobile.
6. Press Escape/Close to exit.

The Other Photos browser intentionally remains separate from the Attendee lightbox collection. 



# G. Shared Text

### 37. Open Shared Text

1. Select **Gallery → Shared Text**.
2. Browse public event-scoped Participant posts.
3. Use Event ID/country/category/search filters where available.
4. Open/read the public item.

### 38. View who shared the text

Public Shared Text identifies the Participant who shared it where uploader information is permitted.

This distinguishes personal Participant posts from official Organizer content.

### 39. Open links or supported files

Shared Text can contain useful event information such as:

1. Text
2. Links
3. Supported file references

Use only links/files you trust.

Public Shared Text is intentionally separate from private Participant sharing.



# H. Shared Audio/Video

### 40. Open Shared Audio/Video

1. Select **Gallery → Shared Audio/Video**.
2. Browse public Participant audio/video.
3. Filter by event or other available criteria.
4. Play the media directly from its Gallery card where supported.

### 41. Play Public Audio

1. Locate an Audio card.
2. Click/tap Play.
3. Listen to the Participant's public event content.
4. Use the engagement controls where eligible.

### 42. Play Participant Public Video

1. Locate a Video card.
2. Start the video.
3. Use the native media controls.
4. Open comments/reactions where available.

### 43. Participant owner removal

If you uploaded the public Audio/Video:

1. Sign in.
2. Find your media.
3. Select **Remove from Public**.
4. Confirm.
5. Your public clip is removed from the Coxy Events feed.

You cannot use Participant owner controls on Organizer media or another Participant's clip. 

### 44. Organizer publishing permissions

Participant Public Text, Public Audio and Public Video are subject to the settings configured by the event's Organizer.

If an Organizer disables a public content type:

1. Existing permitted content may remain according to moderation rules.
2. New public submissions of that type are blocked.
3. Private Participant content remains separate.



# I. Organizer Public Event Videos

### 45. Open Public Event Videos

1. Open the Gallery/Event Video area.
2. Browse videos uploaded directly by Event Organizers.
3. These videos are different from Participant Shared Video.
4. Select a video to play it.

### 46. Play an Organizer Event Video

1. Find the Event Video.
2. Press Play.
3. Use the browser's video controls.
4. Review its event/caption information.

### 47. Filter Event Videos

Use available filters such as:

1. Event
2. Country
3. Search
4. Month
5. Year

Only active public videos for eligible events should be returned.



# J. Public Media Ratings

### 48. Rate eligible public media

Ratings are available for eligible:

* Participant public photos
* Organizer public photos
* Public audio
* Public video

To rate:

1. Sign in with a verified Participant or Organizer account.
2. Find the media.
3. Select the desired star rating.
4. Submit.
5. The public media rating updates.

Check-in/Attendee photographs are deliberately excluded from this engagement system. 

### 49. Understand average ratings

1. Open an eligible media card.
2. Review the displayed star score.
3. The score represents ratings submitted through the public-media engagement system.
4. Your own submitted rating can be updated according to the available interface.



# K. Public Media Reactions

### 50. React to media

1. Sign in.
2. Locate an eligible Public Photo/Audio/Video.
3. Select a reaction, such as:

   * ❤️
   * 👍
   * 😂
   * 🔥
4. The reaction is recorded for that media item.
5. If supported, selecting another reaction replaces your previous reaction.

The engagement database keeps the viewer/media relationship uniquely tracked. 



# L. Public Media Comments

### 51. Comment on public media

1. Sign in using a verified Participant or Organizer account.
2. Locate an eligible photo/audio/video.
3. Select **Comments**.
4. Enter your comment.
5. Submit.
6. The comment becomes associated with that media item.
7. Its public comment count updates. 

### 52. Open the dedicated Comments page

1. Click the media's Comments/comment-count action.
2. The discussion opens in its dedicated comments view.
3. Read the existing conversation.
4. Submit your own comment if eligible.
5. Return to Gallery when finished.

This keeps long conversations from making every Gallery card excessively tall.

### 53. Authentication requirement for engagement

Public Gallery browsing does not necessarily require authentication.

However, to:

* Rate
* React
* Comment

you must use an eligible verified signed-in Participant or Organizer account under the current engagement policy.

### 54. Do not rate your own uploaded media

When Coxy Events recognizes you as the uploader:

1. Your own media remains visible.
2. You may manage/comment where permitted.
3. You cannot use the rating/reaction system to artificially rate your own upload.

### 55. Attendee photographs are excluded

Do not expect stars/reactions/comments on ordinary attendance/Check-in photos.

The engagement schema explicitly applies to public Participant/Organizer photos, public audio and public video—not Attendee evidence. 



# M. Organizer Public-Gallery Controls

### 56. Understand event Gallery enable/disable

The Organizer controls whether an event participates in the Public Gallery.

When Gallery is enabled:

1. Eligible public Attendees can appear.
2. Public Participant photos can appear.
3. Organizer Event Photos can appear.
4. Shared Text can appear.
5. Shared Audio/Video can appear.

When the Organizer disables the Gallery, that event's public Gallery material is suppressed from normal public presentation. 

### 57. Only active/public content is shown

Gallery feeds should display only content that satisfies the relevant visibility rules, for example:

1. Event is published/eligible.
2. Event is not deactivated.
3. Public Gallery is enabled.
4. Media record is active.
5. The relevant Participant/Organizer visibility setting permits public display.

Organizer Event Photos follow these restrictions. 



# N. Marketplace from Gallery

### 58. Open Marketplace

1. Open **Gallery → Marketplace**.
2. Browse products and services.
3. Search/filter listings as needed.
4. Open a listing to view details.
5. Sign in when buying/selling requires authenticated identity.

Marketplace can include event merchandise, gifts, apparel, graphics, caps, souvenirs, transport, catering, venue services, training materials and digital products. 

### 59. Buy from Marketplace

1. Open a Marketplace listing.
2. Review the seller and product.
3. Add to Cart where applicable.
4. Continue to Checkout.
5. Select one of the seller's supported payment methods.
6. Enter shipping details for physical products.
7. Complete payment.
8. Track the order through Marketplace order controls.

Marketplace is linked from Gallery but remains its own commerce module.



# O. Community Search

### 60. Open Community Search

1. Open the Gallery menu.
2. Select **Community search**.
3. Enter the available search criteria.
4. Search for relevant community/event information.
5. Open the resulting item where supported.

Community Search is presented as a separate Gallery navigation destination. 



# P. External IPFS Browse

### 61. Open External IPFS Browse

1. Open Gallery.
2. Select **External IPFS browse**.
3. Use it for legacy/external IPFS/Lighthouse-related event content where applicable.
4. Keep this separate from the current local/public Organizer Photo and Event Video systems.

The original Gallery included a retrieval-first IPFS/Lighthouse browsing capability. 



# Q. Mobile Gallery

### 62. Use Gallery on mobile

1. Open Gallery on the phone.
2. Use the Gallery menu by tapping rather than relying on desktop hover.
3. Event/media grids automatically reduce the number of columns.
4. Public-media cards stack for narrow screens.
5. Images retain their responsive proportions.

### 63. Mobile lightbox navigation

1. Tap an image.
2. View it full-screen/in the lightbox.
3. Swipe left/right where supported.
4. Close the lightbox to return to the grid.

### 64. Mobile Public Media cards

On narrow mobile displays:

1. Public-media cards stack into a single-column presentation.
2. Engagement controls are kept below the media.
3. Reactions remain compact and centered.
4. This prevents photo/video cards becoming too narrow to use comfortably.



# R. Commercials and Advertising

### 65. Desktop advertisements

On desktop:

1. Gallery pages can show commercial advertisements in the side rails.
2. Multiple advert cards rotate/use the available commercial positions.
3. Click an advert only when you want to visit its target page.
4. Advertisement images maintain their aspect ratio rather than being stretched.

### 66. Mobile Commercials

On phones:

1. Desktop side rails disappear because there is insufficient horizontal space.
2. Scroll toward the bottom of the page.
3. The adverts are presented under **Commercials**.
4. Tap a commercial to open its configured destination.



# S. Gallery Reliability

### 67. Independent Gallery feed loading

Gallery is designed so one broken feed does not freeze everything.

If, for example, a media API is slow:

1. Events/categories can still load.
2. Other Gallery sections can still render.
3. The failing request eventually times out.
4. Gallery does not remain indefinitely stuck waiting for one endpoint.

Current Gallery reads have timeout protection and use settled/concurrent loading. 

### 68. Concurrent Gallery loading

When Gallery opens:

1. Categories can begin loading.
2. Events can begin loading.
3. Public media feeds can begin loading.
4. They do not have to complete strictly one after another.
5. Available results render as their respective feeds succeed. 

### 69. Large Gallery archives

The Gallery architecture is designed to avoid loading every large image at full size simultaneously.

The underlying Gallery architecture includes:

1. Dynamic search
2. Filtered browsing
3. Paginated/limited results
4. Lazy image presentation
5. Fullscreen lightbox viewing

These features make larger public archives more practical. 



# T. Gallery Themes and Event Context

### 70. Event-specific themes

1. Open an event from Gallery.
2. Coxy Events can apply that event's Organizer-selected theme.
3. View Event, RSVP, attendance, feedback and Gallery-related views can retain the event context.
4. Opening another event can apply that event's own theme instead.
5. Public Gallery visitors cannot modify an Organizer's theme.

# U. Recommended Gallery Visitor Workflow

**Gallery → Browse Events → Search/Filter → View Event → Join Event → Attend → Gallery Attendees → Public Photos → Event Photos/Videos → Shared Text → Shared Audio/Video → Rate/React/Comment → Marketplace.**

A Participant using Gallery after an event:

**My Events → Gallery → Attendees → Public Photos → Upload/manage own Public media → React/comment on other public media → Review Event Videos → Browse Marketplace.**

An Organizer reviewing the public result of an event:

**Organizer → View Gallery → Filter by Event ID → Verify Attendees → Public Photos → Event Photos → Event Videos → Shared Text → Shared Audio/Video → Moderate anything inappropriate.**


