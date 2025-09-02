# Summary of User Feedback

We used a Google [form](https://docs.google.com/forms/d/e/1FAIpQLSdpNVwJkldfLiQ42pFO5Ic7PHw8KhOeu2THb0UgA64tP-1z4w/viewform?usp=header) to collect users' feedback after trialing some of the core features of our app.

### Summary(10 testers, so far):

**Highlights**

Overall design, font, animations, and colour scheme praised; concept is appealing.

Core flows (Google Sign-In, map, leaderboard, badges) generally work, but there are several mobile-first, access-control, and UI consistency gaps.

Key Issues by Area

**Auth / Sign-Up**

“Sign in with Google” triggers native “Please fill in this field” validation and, for one user, a “sign-up failed” notice.

Request to add a Logout button.

**Navigation & Mobile**

On 360×800, app is “extremely difficult to use”; some left-nav icons disappear at larger widths.

Navbar clipped on first tab; Leaderboard tab not visible on mobile; labels under icons suggested.

**Profile**

If signed in with Google, password change shouldn’t be shown by default.

Add profile pictures; make the profile icon clearer; show a “Change password” button instead of inline fields.

Brief explanatory text about what the profile page is for.

**Leaderboard**

Align refresh button with period dropdown; make controls same width.

Improve empty state (e.g., “show all participants” or helpful copy); increase table width to avoid ID wrapping.

Add small avatar per player.

**Admin / Dashboard / Badges**

Create Badge route fails (console error referencing handleUserUpdate).

Admin page visible to non-admins; admin privilege table truncated.

UI polish: missing page heading; off-centre buttons; small buttons on mobile; low-contrast input placeholders; inconsistent spacing; “Image URL” unclear (explain where it’s used); add loading indicator.

For Location Creation: add a tappable map; clarify radius units (m vs km).

**Home Page & Onboarding**

Heading colour inconsistent; text hard to read.

Add first-time guide/tour and a clear value statement (e.g., “Find collectibles on campus and challenge friends”).

**Security / Access Control**

Public access to API endpoints (e.g., /leaderboard) flagged—confirm intent; These are intentional. They are one of the 4 requested API endpoints.

Feature Requests

PWA/“download as an app”.

More varied nav icons; badges on the home page; move “My Collectibles” lower.



# Feedback Implementation

We implemented changes to the icons on the navigation bar as suggested by one of the test users.

Before:

<img width="390" height="815" alt="image" src="https://github.com/user-attachments/assets/6b6f8d7f-1667-4482-8b71-3ab4eee8d594" />


After:

<img width="326" height="809" alt="image" src="https://github.com/user-attachments/assets/8fa2d39c-8e89-47f3-b097-de0347c0ac54" />

We ensured that regular users could not see the Admin page after a user pointed out that they could.

Before: 

<img width="1830" height="801" alt="image" src="https://github.com/user-attachments/assets/201a53e2-f8c9-4309-b611-97be131b2190" />


After: 

<img width="1741" height="833" alt="image" src="https://github.com/user-attachments/assets/ff11df63-56f7-4c44-bad1-ee0d9a0002c2" />

“Sign in with Google” triggers native “Please fill in this field” validation.

Before: 
<img width="100%" height="805" alt="image" src="https://github.com/user-attachments/assets/43b5c816-0181-4912-94b1-770d9760c2b2" />


After: 
<img width="100%" height="835" alt="image" src="https://github.com/user-attachments/assets/3793cb36-23a1-4961-ab1b-b01aec2e188f" />
