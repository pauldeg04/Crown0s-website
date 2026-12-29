# Crown Head Spa Website — Work Log

Running log of changes made to the public website, newest entry on top.

---

## 2026-12-29 — Security: hidden folders were publicly downloadable

- The hosting ignore rule `**/.*` does not cover files inside hidden folders, so `.git` and `.claude` were being uploaded and anyone could download them.
- Added `**/.*/**` to `firebase.json` and redeployed hosting. Checked: those paths now return 404.
- Pages were left as they were live. The 2026-12-20 branch address change is committed but still **not deployed**. (Deployed later on 2026-12-29 at the user's request; all 114 live files match the repository.)
- Do not roll hosting back to a release before this date; it would publish the folders again.
- No user-facing change, so the manual is unchanged.

## 2026-12-20 — Branch addresses match Google Maps

**Requested by:** User — make the branch addresses on the site match the Google Maps listings; picked the complete version.

- Biñan: "GF, Lordes 88 Commercial Building, National Highway, Biñan, Laguna 4024" (was "GF, Lordes Bldg., National Highway, Biñan, Laguna").
- Calamba: "Unit 1, Ground Floor, Dynasty Building, National Highway, Brgy. Halang, Calamba, Laguna 4027", landmark "(opposite Puregold Halang)" kept (was "Dynasty Building, Brgy. Halang, Calamba, Laguna").
- Pages: branches, head-spa-binan, head-spa-calamba, head-spa-santa-rosa, head-spa-alabang-muntinlupa, head-spa-las-pinas-paranaque, head-spa-cabuyao. JSON-LD `streetAddress` updated and `postalCode` added on the two branch pages.
- Map embeds, Get Directions and `hasMap` now search the business name plus address so they land on the Maps listing.

**Status:** Prepared, not deployed.

---

## 2026-10-27 (9) — Book page popup is controlled from CrownOS

**Requested by:** User — the Book page popup poster should be managed from CrownOS (Promotions > Pop up Poster).

- [js/main.js](js/main.js): `initPromoModal` now asks `getPopupPoster()` which reads Firestore `popupPoster/bookPage`. Active + not past `showUntil` → that image pops up; off/expired/removed → no popup. Doc never created, Firestore error, or no answer within 2.5s → the poster built into [book.html](book.html) (Comfort Treat) as before.
- The session "seen" flag now stores the poster URL, so a newly uploaded poster shows again to people who closed the old one.
- Tested locally with a stubbed Firestore (missing / off / on).

**Deployed:** `npx firebase-tools deploy --only hosting`.

---

## 2026-10-27 (8) — Promos page: poster carousel

**Requested by:** User — automatic gallery of promo posters on the Promos page, managed from CrownOS.

- [promos.html](promos.html): new carousel section under the hero (hidden until posters load; stays hidden if there are none). Loads the Firebase app + Firestore SDKs and [js/firebase-init.js](js/firebase-init.js).
- [js/promo-carousel.js](js/promo-carousel.js) (new): reads the `promoPosters` collection, keeps posters that are active and not past `showUntil`, sorts by `order`, auto-advances every 5s; arrows, dots, swipe, pauses on hover/focus/hidden tab; respects reduced-motion.
- [css/style.css](css/style.css): `.promo-carousel*` styles; the stage takes the aspect ratio of the first poster.
- Posters are uploaded in CrownOS (Marketing > Promotions > Promo Posters tab). The Firestore rule making `promoPosters` publicly readable lives in CrownOS's `firestore.rules`.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com/promos.

---

## 2026-10-27 (7) — SEO: service-area landing pages for the south

**Requested by:** User — expand the target market toward southern Metro Manila without opening a new branch, so Biñan and Calamba stay the only branches.

- New pages, each pointing at a real branch and honest that there is no branch in the named area: [head-spa-alabang-muntinlupa.html](head-spa-alabang-muntinlupa.html), [head-spa-las-pinas-paranaque.html](head-spa-las-pinas-paranaque.html), [head-spa-santa-rosa.html](head-spa-santa-rosa.html) (Biñan) and [head-spa-cabuyao.html](head-spa-cabuyao.html) (Calamba). Each has a keyword H1, directions, parking, five popular treatments with Regular/VIP prices, hours, four FAQs with matching `FAQPage` JSON-LD, canonical, title and meta.
- Facts supplied by the user — Biñan: about 10 mins from SLEX Mamplasan Exit; up to 4 shared parking slots with co-tenants plus a nearby mall. Calamba: about 15 mins from SLEX Turbina Exit, along the highway going to Pansol and Los Baños; up to 8 shared slots plus the supermarket across the road. No travel times from Alabang/Las Piñas/Cabuyao were invented.
- [head-spa-binan.html](head-spa-binan.html) and [head-spa-calamba.html](head-spa-calamba.html): new "Visiting from nearby?" section linking to the area pages.
- [sitemap.xml](sitemap.xml): four new URLs at priority 0.8 (16 total).
- The prices on these pages are copied from the services page — update both if prices change.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com.

---

## 2026-10-27 (6) — SEO: titles, meta descriptions and structured data

**Requested by:** User — items 2 and 4 of the SEO audit (schema for prices/services, new titles and meta descriptions), plus FAQ schema and branch coordinates.

- Titles and meta descriptions rewritten (title 44–54 chars, description 112–149) with service, location and real prices/hours/phones, and the matching `og:*` / `twitter:*` tags, for [index.html](index.html), [services.html](services.html), [branches.html](branches.html), [promos.html](promos.html), [gallery.html](gallery.html), [testimonials.html](testimonials.html), [contact.html](contact.html), [about.html](about.html) and [book.html](book.html). Not touched: the two branch pages, careers, privacy.
- JSON-LD: [index.html](index.html) now has a `HealthAndBeautyBusiness` (`@id` `https://crownheadspa.com/#business`, logo, Facebook, priceRange ₱350–₱5,500, areaServed Laguna, links to both branches). [services.html](services.html) has 13 `Service` entries with a Regular `Offer` and a VIP `Offer` where a VIP price exists (massages: Regular only). [head-spa-binan.html](head-spa-binan.html) and [head-spa-calamba.html](head-spa-calamba.html) gained `@id`, `parentOrganization`, `priceRange`, `areaServed`, `sameAs`, `hasMap` and `geo` (coordinates supplied by the user from Google Maps: Biñan 14.331444746580159, 121.08880201224095; Calamba 14.200096051249973, 121.16512887553337).
- [contact.html](contact.html): `FAQPage` JSON-LD built from the five visible FAQ items. Schema text must keep matching the visible FAQ — update both together.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com.

---

## 2026-10-27 (5) — SEO: keyword headings and consistent "Pure Head Spa" naming

**Requested by:** User — fix the "Pure Head Spa" vs "Signature Head Spa" inconsistency and put keywords in the H1/H2s (items 1 and 2 of the SEO audit).

- Naming: [index.html](index.html) card "Signature Head Spa" → "Pure Head Spa" (matches the price list and services page); eyebrow "Signature Services" → "Our Services"; [promos.html](promos.html) "Crown Relief Plus" → "Crown Relief" (no "Plus" in CrownOS). "Pure Head Spa" was chosen because the latest price list uses it — the user did not pick explicitly.
- H1s now carry the service and location: homepage "Head Spa & Massage in Biñan and Calamba, Laguna" (the old "Your Royal Relaxation Awaits" became the eyebrow above it), services, branches, promos, gallery, testimonials, contact, about and book. The two branch pages already had good H1s and were not touched.
- Homepage H2s reworded to include "head spa" / the branch names, e.g. "This month's head spa promos", "A peek inside our Biñan and Calamba head spa", CTA "Stress Ends Here — Book Your Head Spa".
- Not changed: page `<title>` tags and meta descriptions.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com.

---

## 2026-10-27 (4) — Services page: latest price list, Kiddie Calm Deals

**Requested by:** User — put the latest price list on the website: Regular and VIP prices only (no First Timer rate), no "other services", ignore the flyer layout, and add Kiddie Calm Deals.

- [services.html](services.html): every service now shows its duration pill beside the category tag and its price at the right. Head Spa and Combos show Regular + VIP (Reset ₱1,200/₱600, Serenity ₱2,000/₱1,000, Detox & Glow ₱4,000/₱2,000, Reset Duo ₱2,100/₱1,500, Serenity Set ₱3,400/₱2,300, Recovery Ritual ₱5,500/₱3,400). Massages show Regular only because the price list gives no VIP rate (Relax ₱900, Relief ₱1,400, Recovery ₱2,000).
- New **Kiddie Calm Deals** section (30 mins, ages 5–12 with guardian): Little Crown Head Spa ₱700/₱350, Family Duo ₱1,800/₱899, Family Trio ₱3,100/₱1,550, Family Royal Four ₱4,300/₱2,400, plus a note under the list.
- Inclusions updated to the price list: Relief = Double Treat (Herbal Pack, Hot Stones), Recovery and Recovery Ritual = Triple Treat (Herbal Pack, Hot Stones, Flameless Ventosa), Serenity Set = Double Treat; "Includes scalp analysis" on Serenity and Detox & Glow; old "Plus" wording dropped. Serenity Set duration shown as 2 hrs 15 mins.
- Removed the old "Available Add-Ons" line (other services are intentionally not listed).
- [css/style.css](css/style.css): `.service-item-price`, `.price-regular`, `.price-vip` (gold), `.price-solo`, `.price-note`; duration pill restyled when inside the heading.
- Left as is: "30% OFF your first visit" copy in the services hero and homepage.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com/services.

---

## 2026-10-27 (3) — Services page: massage and combo durations synced to CrownOS

**Requested by:** User — noticed the Pure Body Massage durations on the Services page didn't match the CrownOS Service Master; confirmed CrownOS is correct.

- [services.html](services.html): Crown Relax `60 / 90` → `60 mins`, Crown Relief `60 / 90` → `90 mins`, Crown Recovery `90 / 120` → `120 mins`, The Serenity Set `105` → `135 mins` (Serenity 45 + Relief 90). Removed the "Plus option (…mins) includes…" wording; Relief now states "Includes Hot Stones & Biscuits" and Recovery "Includes the Triple Treat…, Biscuits & Nuts, and a Special Treat Dessert". Relax no longer mentions the Herbal Pack (no Plus version in CrownOS).
- [book.html](book.html): fallback template option "The Serenity Set (105 mins)" → 135. The live dropdown is built from `crownServiceMasterList` and was already correct.
- Not changed: the fallback `<template>` in book.html still lists archived services (Signature, Detox Flow, Thermal Calm, Warm Glow) and lacks Relax/Relief/Recovery.

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com/services.

---

## 2026-10-27 (2) — SEO: canonical tags on all indexable pages

**Requested by:** User — second fix from the SEO/UX audit.

- Added `<link rel="canonical">` (absolute `https://crownheadspa.com/...`, no `.html`, no trailing slash except the homepage, matching `cleanUrls` and the sitemap) right after the meta description in [index.html](index.html), [about.html](about.html), [services.html](services.html), [branches.html](branches.html), [gallery.html](gallery.html), [promos.html](promos.html), [testimonials.html](testimonials.html), [contact.html](contact.html), [book.html](book.html), [careers.html](careers.html) and [privacy.html](privacy.html).
- [head-spa-binan.html](head-spa-binan.html) and [head-spa-calamba.html](head-spa-calamba.html) already had correct canonicals. [promotions.html](promotions.html) intentionally left without one (disallowed in robots.txt).

**Deployed:** `npx firebase-tools deploy --only hosting` → https://crownheadspa.com.

---

## 2026-10-27 — SEO: robots.txt was never reaching production

**Requested by:** User — SEO/UX audit of crownheadspa.com for expansion toward southern Metro Manila; first fix from the audit.

- [firebase.json](firebase.json): removed `"*.txt"` and `"!robots.txt"` from `hosting.ignore`. Firebase's ignore list doesn't support the `!` negation, so `*.txt` excluded [robots.txt](robots.txt) from every deploy and `/robots.txt` returned Firebase's 404 page. robots.txt is the only `.txt` file in the site, so nothing else is newly published.
- robots.txt content unchanged: allows all, disallows `/promotions` and `/payday-promo`, and points to `https://crownheadspa.com/sitemap.xml`.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/robots.txt.

---

## 2026-10-20 (2) — Promotions page: "Please confirm your order" pop-up

**Requested by:** User — a final confirmation pop-up when the client clicks Order Voucher.

- [js/promotions.js](js/promotions.js): after the form validates, `confirmPromoOrder()` shows a pop-up summarising branch, date, time, name, contact, email, notes, each guest's service + promo price and the total, with a 1-hour-hold reminder. **Confirm Order** sends the order as before; **Go Back**, Esc or clicking outside cancels — nothing is sent and no slot is held until confirmed.
- [css/style.css](css/style.css): `.promo-confirm-*` styles.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/promotions.

## 2026-10-20 — Promotions page: month calendar + time slots, renamed from Payday Sale

**Requested by:** User — copy the month-calendar + time-slot layout (colors stay on-brand) and rename Payday Sale to Promotions.

- [promotions.html](promotions.html) (was `payday-promo.html`) / [js/promotions.js](js/promotions.js) (was `payday-promo.js`): the bed-by-time grid is replaced by a month calendar (left) and the chosen day's open start times in 2 columns (right, 30-minute steps, no header text so the list isn't cut off). A time is open only if every guest can get their own bed for their whole service; it re-evaluates when guests/services change. Picking a time fills Preferred Time + beds and scrolls to the form. Still uses `getPaydaySaleAvailability` / `submitPaydayVoucherOrder` unchanged. The hold-countdown on the grid is gone (held times just show as unavailable).
- [css/style.css](css/style.css): new `.promo-cal-*` / `.promo-slot` styles; old grid styles removed.
- [firebase.json](firebase.json): 301 redirect `/payday-promo` → `/promotions` so old links keep working. [robots.txt](robots.txt) disallows `/promotions` too.
- Visible wording "Payday Sale" → "Promotions" / "promo"; the internal `[Payday Sale Promo]` notes tag is kept (CrownOS matches on it).

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/promotions.

## 2026-09-20 (3) — Payday promo: can no longer tap an occupied/held spot

**Reported by:** User — tapping a time that was already occupied still selected it and covered the existing card.

- [js/payday-promo.js](js/payday-promo.js): tapping a spot that is occupied or on hold now selects nothing and says so. Guest 1 always sits on the bed tapped (previously the nearest free bed was used if the tapped one was taken — which is why a taken spot seemed to accept the tap); other guests still go on nearby free beds. If the tapped bed isn't free for the whole service, the message says that instead of the generic "not enough beds".

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-20 (2) — Fix: pressing Enter placed the voucher order

**Reported by:** User — after typing a new Preferred Time and pressing Enter, the order was sent (thank-you box shown, 1-hour hold started) before the contact details were filled in.

**Cause:** Enter in any form field triggers the browser's implicit submit; the earlier guard only covered the date field and dropdowns. The contact fields were probably filled by browser autofill, so validation passed.

**Fix:** [js/payday-promo.js](js/payday-promo.js) now blocks Enter (and the phone keyboard's Go) in every field except the notes box; the order is sent only by pressing **Order Voucher**.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-20 — Payday Sale promo: form reordered around the calendar

**Requested by:** User — order should be Name, Number of Guests, a service per guest, then the calendar, then the rest of the info.

- [payday-promo.html](payday-promo.html): the single form now has two cards with the calendar between them — **Name / Number of Guests / Guest 1…N services**, then the **calendar** (Branch, Date, grid), then **Preferred Time, Contact Number, Email, Notes** and the Order Voucher button.
- [js/payday-promo.js](js/payday-promo.js): picking a time scrolls down to the details card; because Branch/Date are now inside the form, a successful order keeps them (so the client still sees their held slot) instead of letting `reset()` clear them; Enter in the date/branch fields no longer submits the order.
- [css/style.css](css/style.css): `scroll-margin-top` for the details card.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (16) — Payday Sale promo: Number of Guests + a service per guest

**Requested by:** User — after Name, ask for Number of Guests; list Guest 1…N beside a services dropdown for each.

- [payday-promo.html](payday-promo.html) / [js/payday-promo.js](js/payday-promo.js): the single Services field and Number of Companions are replaced by **Number of Guests** (1–4, required) and, under it, a "Guest 1 … Guest N" row per guest, each with its own Payday service dropdown (same struck-out original price format). Tapping the calendar needs the guest count and every guest's service first. Each guest's card is drawn at their own service length ("G1"…"G4", different heights), all starting at the chosen time on separate beds — found with a small backtracking search, and the hour is only accepted if every guest fits. Changing guests/services clears the picked time. The order sends `guests: [{serviceName}]` and the previewed `beds` to `submitPaydayVoucherOrder`, which re-checks and holds each bed for its own service length.
- [css/style.css](css/style.css): `.promo-guest-row` layout (label beside dropdown).

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (15) — Payday Sale promo: "Order Voucher" with a 1-hour hold + countdown

**Requested by:** User — the button becomes **Order Voucher**; the chosen slot is held for 1 hour (countdown from 59:59) and shown to whoever opens the page; unplotted holds expire and free the beds again.

- [payday-promo.html](payday-promo.html) / [js/payday-promo.js](js/payday-promo.js): button renamed; submit now calls the new `submitPaydayVoucherOrder` Cloud Function (`Income Report/functions/index.js`) with the service, time, chosen bed, companion count, email and notes instead of `submitBookingRequest`. The calendar draws each held stretch as an amber "On hold" card with a live mm:ss countdown (new legend entry), counts held time as unavailable for picking, refreshes when a timer ends, and re-polls every 30 s (not while the visitor is mid-pick). After a successful order the same branch/date stays on screen so the client sees their own held slot counting down; a "slot taken" reply reloads the grid.
- [css/style.css](css/style.css): `.promo-grid-held` / `.promo-hold-timer`.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (14) — Payday Sale promo: service duration + companion cards preview on the calendar

**Requested by:** User — picking a 90-min service with 2 companions should show the 90-minute card on the grid, plus companion cards created automatically.

- [js/payday-promo.js](js/payday-promo.js): the service and companion count must be chosen before tapping a time. A tap now previews a card the full length of the service on one bed ("You") and one matching card per companion ("C1", "C2", "C3") on the nearest other open beds at the same time. A time is only accepted if every card fits — each bed free for the whole duration and inside its window — otherwise a message explains, and it tries the next hour first. Changing the service or companions clears the picked time. Service options now carry their duration (`data-duration`).
- [css/style.css](css/style.css): companion cards use a different colour from the main card.
- [payday-promo.html](payday-promo.html): hint copy updated.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (13) — Payday Sale promo: required email + number of companions (max 3)

**Requested by:** User — email is now required (the voucher is sent there), and a companion count (number only, max 3 = 4 guests, all branches) must be chosen before a time can be picked on the calendar.

- [payday-promo.html](payday-promo.html): Email is required (with error + "voucher will be sent here" hint); new required **Number of Companions** select (None / 1 / 2 / 3).
- [js/payday-promo.js](js/payday-promo.js): tapping the calendar without a companion count shows a prompt and scrolls to that field. With one chosen, a time is only picked if that hour has at least as many open beds as guests (1 + companions), otherwise a message says how many are open; changing the count clears an already-picked time. On submit the notes read `[Payday Sale Promo] Guests: N (1 + K companions)…`, so staff see the group size in CrownOS (companion names aren't collected — `submitBookingRequest` isn't changed).

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (12) — Payday Sale promo: original price struck out beside the Payday price

**Requested by:** User — in the Services list, show the original price struck out next to the Payday Sale price.

- [js/payday-promo.js](js/payday-promo.js): each option now reads `Service (mins) - Category — ~~₱Regular~~  ₱Payday`. `<option>` text can't be styled, so the strikethrough uses combining strikethrough characters (U+0336), which render in every native dropdown including phone pickers. Only shown when the Regular price is higher than the Payday price.
- `getPaydaySaleServices` (`Income Report/functions/index.js`) now also returns `regularPrice` (nothing else new).

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo, and `functions:getPaydaySaleServices`.

## 2026-09-19 (11) — Payday Sale promo: "Preferred Treatment" renamed to "Services"

**Requested by:** User — rename the field; only services ticked Available for Payday in CrownOS are listed (already the case since the previous entry).

- [payday-promo.html](payday-promo.html) / [js/payday-promo.js](js/payday-promo.js): label, placeholder, error and status messages now say "Services" / "service" instead of "Preferred Treatment" / "treatment".

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (10) — Payday Sale promo: treatments now come from CrownOS

**Requested by:** User — only services marked "Available for Payday" (with their Payday Sale price) should be offered.

- [payday-promo.html](payday-promo.html): the hardcoded treatment list is gone; the dropdown starts as "Loading treatments…".
- [js/payday-promo.js](js/payday-promo.js): `initPromoServices()` fills it from the new `getPaydaySaleServices` Cloud Function (`Income Report/functions/index.js`) — name, duration, category and ₱ Payday price per option. Shows a message if there are none or the call fails.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (9) — Payday Sale promo: Preferred Time input no longer overflows its box

**Requested by:** User — the Preferred Time input box extended past the form border on phone.

- [css/style.css](css/style.css): `input[type="time"]` now gets the same treatment as `input[type="date"]` (`appearance: none`, `min-width: 0`, `max-width: 100%`) — iOS Safari ignores `box-sizing` on native time inputs, same bug already fixed for the date field.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (8) — Payday Sale promo: calendar fits the screen width

**Requested by:** User — 50% was too small; instead make the grid fit a phone's width with no sideways scrolling.

- [css/style.css](css/style.css): bed columns are now `minmax(0, 1fr)` so the grid always fills the card width (no horizontal scroll); tighter time column/padding under 560px.
- [js/payday-promo.js](js/payday-promo.js): hour height set to 54px (`PX_PER_MIN` 0.9), between the original 72px and the too-small 36px.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (7) — Payday Sale promo: calendar cells shrunk to 50%

**Requested by:** User — make each calendar box 50% smaller, horizontally and vertically.

- [js/payday-promo.js](js/payday-promo.js): `PX_PER_MIN` 1.2 → 0.6 (hour row 72px → 36px). The bed's From–To window moved into the header's tooltip and the "Occupied" label into a tooltip, since neither fits the smaller cells.
- [css/style.css](css/style.css): bed columns fixed at 34px (was ~64px), time column 62px, smaller header/marker text.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (6) — Payday Sale promo: form moved above the calendar

**Requested by:** User — swap the positions so the booking form is on top.

- [payday-promo.html](payday-promo.html): order is now hint → booking form → Branch/Date + calendar; hint copy says "the calendar below". Clicking the calendar still fills Preferred Time and scrolls (now up) to the form.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (5) — Payday Sale promo: 1-hour click steps + auto-scroll to form

**Requested by:** User — clicking should snap to the exact hour, then jump to the form.

- [js/payday-promo.js](js/payday-promo.js): `attachPicking()` now snaps to the hour (moves to the next free hour if the clicked hour is taken), marker covers the full hour, and it smooth-scrolls to `#promoBookingForm` after a pick.
- [css/style.css](css/style.css): `scroll-margin-top` on the form so the sticky header doesn't cover it; marker height now set in JS.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (4) — Payday Sale promo: click the calendar to fill in Preferred Time

**Requested by:** User — clients should click the calendar and have the form's Preferred Time fill in automatically.

- [js/payday-promo.js](js/payday-promo.js): open stretches of a bed's column are now clickable (`attachPicking()`). A click snaps to the nearest 10 minutes, ignores occupied time, times outside the bed's window, past times today, and blocked dates, then fills `#promoFormTime`, drops a gold marker on the grid and shows "Selected … added to the form". The server still re-checks capacity on submit.
- [payday-promo.html](payday-promo.html): hint copy changed from "for reference only" to "tap an open spot".
- [css/style.css](css/style.css): pointer cursor/hover on open columns and `.promo-grid-pick` marker.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (3) — Payday Sale promo: calendar restyled to match CrownOS grid

**Requested by:** User — make the public calendar look like the CrownOS Payday Sale grid.

- [js/payday-promo.js](js/payday-promo.js): replaced the one-bar-per-bed rows with a CrownOS-style timeline grid — navy bed header cells (Bed N + From–To window, red when a bed isn't offered), hour labels down the side, hourly gridlines, grey striped "Occupied" blocks, hatched shading outside a bed's window. Still view-only; same `getPaydaySaleAvailability` data.
- [css/style.css](css/style.css): new `.promo-grid*` rules replace the old `.promo-bed-bar` ones; scrolls sideways on narrow screens.

**Deployed:** `firebase deploy --only hosting` → https://crownheadspa.com/payday-promo.

## 2026-09-19 (2) — Payday Sale promo: bed calendar now shows on blocked dates too

**Requested by:** User — wanted guests to be able to view the calendar even when a date is blocked (before, a blocked date showed only a message and no calendar).

- [js/payday-promo.js](js/payday-promo.js): a blocked date now still renders the per-bed bars, with the "not available" message and reason above them ("Here's the schedule for reference"). Only an empty bed list falls back to message-only.
- [css/style.css](css/style.css): new `.promo-bed-list-blocked` dims/greys the bars on blocked dates.

**Deployed:** `firebase deploy --only hosting` → live at https://crownheadspa.com/payday-promo.

## 2026-09-19 — New unlisted page: Payday Sale promo calendar

**Requested by:** User — wanted a special page for the Payday Sale campaign, reachable only by
whoever is given the direct link (not linked from the site's own nav/footer, and kept out of
search results). Shows a potential client which beds are open, calendar-type, view-only — then
lets them send a simplified booking request, with occupied beds reflecting real bookings.

- New page [payday-promo.html](payday-promo.html) — same site header/footer/chat-widget as every
  other page (so it doesn't feel broken if someone lands on it), but no nav link anywhere points
  to it, `<meta name="robots" content="noindex, nofollow">` in its `<head>`, a matching
  `Disallow: /payday-promo` added to [robots.txt](robots.txt), and it's left out of
  [sitemap.xml](sitemap.xml).
- Body has two parts: (1) a Branch selector + Date picker (prev/next day arrows, defaults to
  today) above one availability bar per bed — green for open, grey for occupied, calling the new
  `getPaydaySaleAvailability` Cloud Function (see `Income Report/functions/index.js`) on every
  branch/date change. Purely a view — no click-to-select, matching the request that this only be
  a schedule *view*, not an editable calendar. (2) A simplified booking-request form below it
  (Name, Preferred Treatment, Preferred Time, Mobile, Email, Notes — no guest rows/companions,
  unlike `book.html`'s full form) that calls the same `submitBookingRequest` Cloud Function
  `book.html` itself uses, so a request lands in CrownOS's normal Booking Requests review exactly
  like any other public-website request — just with a `[Payday Sale Promo]` tag prepended to its
  notes so staff can tell it apart at a glance.
- New [js/payday-promo.js](js/payday-promo.js) — self-contained, doesn't touch or depend on
  `book.html`'s own form logic in [js/main.js](js/main.js) (different element ids, so
  `main.js`'s `initBookingForm()` simply no-ops on this page); `main.js` is still loaded
  alongside it for the shared header/footer/cookie-consent/chat-widget behavior every page gets.
- New CSS block in [css/style.css](css/style.css) (`.promo-calendar-card` and friends) for the
  Branch/Date controls, the legend, and each bed's availability bar.

**What wasn't touched:** `book.html`'s own booking form, `getAvailableSlots`, and
`submitBookingRequest` — the promo page reads a brand-new Cloud Function for its calendar and
calls the *existing* `submitBookingRequest` unmodified for its form.

**Deployed:** `firebase deploy --only hosting` → live at https://crownheadspa.com/payday-promo
(no nav link, but reachable directly). The backing Cloud Function was deployed separately from
`Income Report` via `firebase deploy --only functions:getPaydaySaleAvailability`.

---

## 2026-09-18 — Updated branch hours to 1PM–10PM for both branches

**Requested by:** User — Biñan and Calamba branches are now both open
daily from 1PM to 10PM (Biñan's hours moved from 10AM; Calamba's start
time moved from 12PM).

- Updated the shared footer hours line across every page
  ([index.html](index.html), [about.html](about.html),
  [services.html](services.html), [branches.html](branches.html),
  [gallery.html](gallery.html), [promos.html](promos.html),
  [testimonials.html](testimonials.html), [contact.html](contact.html),
  [careers.html](careers.html), [book.html](book.html),
  [privacy.html](privacy.html), [head-spa-binan.html](head-spa-binan.html),
  [head-spa-calamba.html](head-spa-calamba.html)) to
  "Biñan open daily 1PM–10PM · Calamba open daily 1PM–10PM".
- [branches.html](branches.html): updated each branch card's hours line
  to "Open daily, 1:00 PM – 10:00 PM".
- [contact.html](contact.html): updated the FAQ hours line to match.
- [book.html](book.html): updated the "business hours" copy in the
  booking confirmation notice (both the inline note and the success
  message) to reflect 1PM–10PM.
- [head-spa-binan.html](head-spa-binan.html) and
  [head-spa-calamba.html](head-spa-calamba.html): updated the
  `HealthAndBeautyBusiness` JSON-LD `openingHours` to `Mo-Su 13:00-22:00`
  and the body copy hours line to match.

## 2026-09-12 — Local SEO: homepage copy + Biñan/Calamba landing pages

**Requested by:** User — forwarded SEO consultant suggestions (homepage
title/hero copy, plus a proposed `/head-spa-laguna` page) and asked for
analysis before implementing.

- [index.html](index.html): homepage `<title>`, meta description, and
  Open Graph/Twitter tags updated to `Crown Head Spa | Head Spa &
  Massage in Laguna` (dropped the consultant's "Best" claim — no
  reviews/ranking on the page to back an unsubstantiated superlative).
  Added a descriptive sentence under the existing "Your Royal
  Relaxation Awaits." hero headline naming the location and services,
  without replacing the branding copy.
- Instead of a single `/head-spa-laguna` page (which would have
  cannibalized keywords already targeted by [branches.html](branches.html)
  and the homepage), added two dedicated per-branch landing pages:
  [head-spa-binan.html](head-spa-binan.html) and
  [head-spa-calamba.html](head-spa-calamba.html), each with unique
  content, its own title/meta/OG tags, and `HealthAndBeautyBusiness`
  JSON-LD for its address/phone/hours.
- [branches.html](branches.html): added an internal link from each
  branch card to its new head-spa-{branch} landing page.
- Added [sitemap.xml](sitemap.xml) and [robots.txt](robots.txt) (none
  existed before) so the new pages get crawled/indexed.
- [firebase.json](firebase.json): added the two new page routes to the
  no-cache header list, and excepted `robots.txt` from the `*.txt`
  ignore rule so it actually deploys.

**Status:** Deployed to production (`crownheadspa.web.app`).

---

## 2026-09-08 — Comfort Treat poster swapped to updated design

**Requested by:** User — sent a revised Comfort Treat poster (graham
crackers with chocolate-dipped pretzel sticks, "soft marshmallows and
crispy graham crackers" copy) to replace the first version.

- [images/promo-comfort-treat.jpg](images/promo-comfort-treat.jpg):
  replaced in place with the new poster, same encoding (600×900 JPEG).
- [book.html](book.html): alt text and the sr-only dialog heading
  updated to match the new poster's wording ("soft marshmallows and
  crispy graham crackers" instead of "marshmallows and graham
  crackers" / "crunchy graham crackers, and sweet marshmallow bites").

**Status:** Deployed to production (`crownheadspa.web.app`).

---

## 2026-09-07 — Comfort Treat promo popup on booking page

**Requested by:** User — wants the new "Comfort Treat" poster (hot
chocolate with marshmallows and graham crackers) to pop up on the booking
page, the same way the extended opening rates promo did before.

- Re-added the promo popup pattern (markup/CSS/JS) that was removed on
  2026-08-31, now pointing at the new poster.
- [images/promo-comfort-treat.jpg](images/promo-comfort-treat.jpg): new
  poster, re-encoded from the 2.2 MB source PNG to a 600×900 JPEG
  (~166 KB).
- [book.html](book.html): `#promoModal` markup restored, with alt text
  and an sr-only heading describing the Comfort Treat offer, and a CTA
  reading "Book Now & Treat Yourself".
- [css/style.css](css/style.css): `.promo-modal*` rules restored
  unchanged from the prior implementation.
- [js/main.js](js/main.js): `initPromoModal()` restored unchanged —
  opens once per browser session (`sessionStorage`), closable via the X,
  backdrop, Escape, or "Maybe later".
- Note: this repo also has other unrelated uncommitted work in progress
  (clean URLs, homepage hero redesign, WhatsApp chat option, booking
  form copy tweaks) spanning most pages. That work was left untouched
  and unstaged — only the promo popup's own hunks were committed here.

**Status:** Deployed to production (`crownheadspa.web.app`).

---

## 2026-09-01 — Booking page Service dropdown shows category

**Requested by:** User — wants each option in the booking form's Service
dropdown to show its category, e.g. `Crown Reset (25 mins) - Head Spa`,
`The Reset Duo (85 mins) - Combo`.

- [js/main.js](js/main.js): `buildServiceSelectHtml()` now appends
  ` - {category}` to each option's label when the live
  `getBookableServices` Cloud Function (CrownOS) returns one, matching
  the format above.
- [book.html](book.html): the built-in `#serviceOptionsTemplate` fallback
  (used if the live call fails) now carries the same `- Category` suffix
  for every option, sourced from the actual categories in CrownOS's
  Service Master List at the time of writing.
- Depends on a matching CrownOS change (`getBookableServices` now returns
  `category`) — see that project's own work log.

**Status:** Deployed to production (`crownheadspa.web.app`).

---

## 2026-09-01 — Service category tags, Kiddie Calm Deals section removed

**Requested by:** User — wanted each service on
[services.html](services.html) to show its category so clients can
identify it more easily, and asked to temporarily remove the Kiddie Calm
Deals section.

- [services.html](services.html): every service item's title now carries
  a small category tag — **Head Spa** (Pure Head Spa section), **Combo**
  (Head Spa + Massage Combos section), **Massage** (Pure Body Massage
  section) — matching the category naming used in CrownOS's List of
  Services (`Package` was recently renamed to `Combo` there too).
- Removed the **Kiddie Calm Deals** section (Little Crown Head Spa, Dad or
  Mom & Mini Duo, Family Calm Package) — "muna" (for now), per the user.
- [css/style.css](css/style.css): added `.service-category-tag`, a small
  pill next to each service title, styled distinctly from the existing
  `.badge` ("Most Popular") so the two don't read as the same thing.

**Note:** the homepage ([index.html](index.html)) still has a "Kiddie
Package" promo card linking to Services — not touched, since it wasn't
part of this request, but it now points to a page with no Kiddie section
on it. Flag if that should also come down.

**Status:** Deployed to production (`crownheadspa.web.app`).

---

## 2026-08-31 — Booking form field order and layout

**Requested by:** User — wanted the fields on the [book.html](book.html)
booking form arranged vertically in the same order a client actually
fills them out, so the two-column layout wasn't confusing.

- [book.html](book.html): reordered fields to Branch → Number of Guest →
  Name & Services → Preferred Date → Preferred Time → Contact Number →
  Email Address → Notes.
- [css/style.css](css/style.css): `.form-grid` and `.guest-row` forced to
  a single column at every screen width (previously two columns side by
  side above 640px/560px), so the fields read top-to-bottom instead of
  left/right pairs.
- [js/main.js](js/main.js): added explicit "Full Name" / "Service"
  labels to each guest row, since the shared `.guest-rows-header` (now
  hidden) no longer lines up with a single-column layout.
- Removed the promo popup modal (markup/CSS/JS) that used to show when
  the booking page opened — pre-existing uncommitted change picked up
  and shipped in the same deploy at the user's request.

**Status:** Deployed to production (`crownheadspa.web.app`).
