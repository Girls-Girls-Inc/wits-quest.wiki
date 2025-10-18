

# Summary of User Feedback

We used a Google [[form](https://docs.google.com/forms/d/e/1FAIpQLSdpNVwJkldfLiQ42pFO5Ic7PHw8KhOeu2THb0UgA64tP-1z4w/viewform?usp=header)](https://docs.google.com/forms/d/e/1FAIpQLSdpNVwJkldfLiQ42pFO5Ic7PHw8KhOeu2THb0UgA64tP-1z4w/viewform?usp=header) to collect users' feedback after trialing some of the core features of our app.

---

## Summary (10 testers so far) – Sprint 2

### Highlights

* Overall design, font, animations, and colour scheme praised; concept is appealing.
* Core flows (Google Sign-In, map, leaderboard, badges) generally work, but there are several mobile-first, access-control, and UI consistency gaps.

### Key Issues by Area

**Auth / Sign-Up**

* “Sign in with Google” triggers native **“Please fill in this field”** validation and, for one user, a “sign-up failed” notice.
* Request to add a **Logout button**.

**Navigation & Mobile**

* On **360×800**, app is “extremely difficult to use”; some left-nav icons disappear at larger widths.
* Navbar clipped on first tab; Leaderboard tab not visible on mobile; labels under icons suggested.

**Profile**

* If signed in with Google, password change shouldn’t be shown by default.
* Add profile pictures; make the profile icon clearer; show a “Change password” button instead of inline fields.
* Brief explanatory text about what the profile page is for.

**Leaderboard**

* Align refresh button with period dropdown; make controls same width.
* Improve empty state (e.g., “show all participants” or helpful copy); increase table width to avoid ID wrapping.
* Add small avatar per player.

**Admin / Dashboard / Badges**

* Create Badge route fails (console error referencing handleUserUpdate).
* Admin page visible to non-admins; admin privilege table truncated.
* UI polish: missing page heading; off-centre buttons; small buttons on mobile; low-contrast input placeholders; inconsistent spacing; “Image URL” unclear (explain where it’s used); add loading indicator.
* For Location Creation: add a tappable map; clarify radius units (m vs km).

**Home Page & Onboarding**

* Heading colour inconsistent; text hard to read.
* Add first-time guide/tour and a clear value statement (e.g., *“Find collectibles on campus and challenge friends”*).

**Security / Access Control**

* Public access to API endpoints (e.g., `/leaderboard`) flagged — confirmed intentional as one of four requested endpoints.

### Feature Requests

* PWA / “download as an app”.
* More varied nav icons; badges on the home page; move “My Collectibles” lower.

---

## Feedback Implementation

### Restricting Admin Page Access

We ensured that regular users could not see the Admin page after a user pointed out that they could.

**Before:**
![Before Admin Page](https://github.com/user-attachments/assets/6b6f8d7f-1667-4482-8b71-3ab4eee8d594)

**After:**
![After Admin Page](https://github.com/user-attachments/assets/8fa2d39c-8e89-47f3-b097-de0347c0ac54)

---

### "Sign in with Google" Validation

“Sign in with Google” now triggers native **“Please fill in this field”** validation.

**Before:**
![Before Google Sign-In](https://github.com/user-attachments/assets/201a53e2-f8c9-4309-b611-97be131b2190)

**After:**
![After Google Sign-In](https://github.com/user-attachments/assets/ff11df63-56f7-4c44-bad1-ee0d9a0002c2)

---

### Quest Detail Page UI Fix

Fixed layout issues on the Quest Detail page.

**Before:**
![Before Quest Detail](https://github.com/user-attachments/assets/43b5c816-0181-4912-94b1-770d9760c2b2)

**After:**
![After Quest Detail](https://github.com/user-attachments/assets/3793cb36-23a1-4961-ab1b-b01aec2e188f)

---

### Map Radius Text Fix

We moved the radius text on the maps page to the bottom as per request.

**Before:** <img src="https://github.com/user-attachments/assets/cce815ba-3acf-46c7-841a-3aa935f5913d" width="400"/>

**After:** <img src="https://github.com/user-attachments/assets/9d0497a9-e655-45d8-9c0a-6aa204c8704a" width="400"/>

---

### Profile Page UI Fix

We changed the profile page to match UI suggestions made by stakeholders.

**Before:** <img src="https://github.com/user-attachments/assets/a595362a-2fab-4313-a370-efece3d63469" width="400"/>

**After:** <img src="https://github.com/user-attachments/assets/7f4acdd3-b11f-468f-831c-9dd149adcd8b" width="400"/>

---

## Summary (19 testers so far) – Sprint 3

### Highlights

**Auth / Sign-Up**

* Strong request for a **Logout button**.

**Navigation & Mobile**

* On 360×800, app is “extremely difficult to use”; UI elements misaligned and narrow (especially profile edit form).
* On larger screens, nav icons (especially Map) disappear off-screen.
* Quests creation page options not centrally aligned.
* Leaderboard tab not visible on some devices; mobile flow confusing without guidance.

**Profile**

* Edit form too narrow; needs better layout.

**Leaderboard**

* Scores not updating correctly.
* Refresh mechanism inconsistent; users request auto-refresh rather than manual.

**Admin / Dashboard / Map**

* Admin page visible to non-admins.
* Map button doesn’t refresh; quests added don’t reflect across pages (state not synced — button remains active even after adding).
* Ongoing quests on dashboard slow to load.
* Rendering the map per quest flagged as costly — suggestion to render once and reuse coordinates.

**Home Page & Onboarding**

* Users confused on first visit; request for:

  * Clear value statement: *“Find cool collectibles on campus and challenge your friends”*.
  * Step-by-step guide / onboarding tour with **“Got it / Skip”** options.
  * Hint when no active quests: *“Let’s get you started”* → redirect to relevant page.
  * Request for a small info/rules page.

**Security / Access Control**

* Public access to API endpoints (e.g., `/leaderboard`) noted — testers unsure if intentional.

### Feature Requests

* PWA / downloadable app option.
* More varied nav icons.
* Cute loading animation instead of popup.
* Add avatars to leaderboard.
* Add **“rules/guidelines”** info page.

---

## Feedback Implementation – Sprint 3

### Loading Animation

Users requested some form of loading animation.

<img src="https://github.com/user-attachments/assets/988c349d-8260-4ca3-83bb-592a10cd00db" width="400"/>

### Mobile Responsiveness

Improved on almost all pages.

<img src="https://github.com/user-attachments/assets/edf9f8a0-b57d-443c-b652-ac3edb4e1cc6" width="400"/>

One user noted that constant popups for page loading became annoying.

<img src="https://github.com/user-attachments/assets/13c16b60-b9b4-47cd-bb36-76fcbc452a98" width="600"/>  

**Solution:** Removed the popups.

### Help / User Guide

Many users asked for some kind of explanation about how to use the app.

![Help Request](https://github.com/user-attachments/assets/63272e19-d7c0-47ff-bead-5f9969a678ba)

---

### Stakeholder Feedback Implementation

**Campus Quest Validation**
After hearing from the stakeholder that all quests added via the ThriftFinders API should be checked for on-campus location, we implemented this change.

<img src="https://github.com/user-attachments/assets/a9762700-0c1d-4e04-a8c5-5c9495d24e37" width="400"/>

**Quizzes Instead of Image Uploads**
Stakeholder suggested removing image uploads in favor of quizzes in quests.

<img src="https://github.com/user-attachments/assets/bf567b10-56a5-42b8-9488-91d650c125b3" width="600"/>  

---
