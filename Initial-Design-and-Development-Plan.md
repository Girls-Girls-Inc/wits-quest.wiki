# Overview
| Sprint    | Pages / Features                |
|-----------|---------------------------------|
| Sprint 1  | - Signup/Login<br>- Profile Edit |
| Sprint 2  | - Dashboard<br>- Map<br>- Quest  |
| Sprint 3  | - Admin Dashboard<br>- Leaderboard |
| Sprint 4  | - Refinements<br>- Promoting users to Admin |

# Sprint 1

## Design Choices

All our design choices were based on the them of Johannesburg and Wits as a location.

### Font

**Headings**: Montserrat
**Text**: Poppins

### Colours

The reason we chose these colours are because they represent Wits colour from the Wits Official Pantone.

<img width="360" height="140" alt="image" src="https://github.com/user-attachments/assets/069f89cc-588d-4883-b798-be92dbd2ae90" />


```css
  --background: #121e22;
  --wits-blue: #002d73;
  --wits-gold: #8b7453;
  --wits-yellow: #ffb819;
```

### Images

All images for badges, profiles and UI will be Johannesburg themed or Wits themed. 

## Login/SignUp

<img width="672" height="813" alt="LoginSignup drawio" src="https://github.com/user-attachments/assets/5fdfac7b-ed3d-4715-a97f-a91afddd31e4" />


**Features and implementation notes**

- **Third‑party auth (OAuth 2.0 / OIDC)**
    - Providers: Google, Discord(extendable).
    - Use hosted/managed auth (e.g., Supabase Auth / Auth.js) to reduce risk.
- **First‑party email/password**
    - Password hashing via Supabase. Enforce strong password policy.
    - Email verification flow with magic link.
- **Forgot password**
    - Email reset link.

## Profile
<img width="1062" height="1492" alt="Profile drawio" src="https://github.com/user-attachments/assets/a512e791-d39b-460f-8621-652d373f6524" />



**Features and implementation notes**

- **Edit profile image & name**
    - Image upload → object storage (Supabase Storage).
- **Update email / password**
    - Requires re‑authentication. Send email change verification.
- **Delete account (user)**
- **View achievements:**
    - Badges
    - **Milestones**: computed from aggregates
- Moderators retains same personal profile controls as user plus links to admin console.

## Public Profile

**Feature and implementation notes**

- View profile picture and display name.
- User choosen **Quests, Collectibles and Milestones.**
- Add friend button.

# Sprint 2

## Dashboard

<img width="1061" height="682" alt="Dashboard" src="https://github.com/user-attachments/assets/1b672ea1-afc3-45ed-b03c-22ac454c9271" />


**Features and implementation notes**

- **Sidebar & Nav**
    - Logo + sections: Home, Quests, Map, Leaderboard, Profile. Active item highlighted; collapsible on mobile.
- **Badges collected**
    - Count from `userInventory`; show latest badge (image + name) query Earnedat. Click opens Profile → Achievements.
- **Locations visited**
    - Distinct locations from LocationId/check-ins; show last location name + time.
- **Ongoing Quests**
    - Top 3–5 in-progress items: title, location name. Row click → Quest detail.
- **Leaderboard**
    - Overall top 10 + show rank.
- **Points**
    - Current Accumulated points
- Quests Completed
    - Number of completed Quests

### Map Page

<img width="1061" height="682" alt="Map drawio" src="https://github.com/user-attachments/assets/b2c89b8e-f3c9-4ce6-b6ef-ee302f904ef8" />


**Features and implementation notes**

- **View all quests & treasure hunts currently available on map**
    - List + filters (type, difficulty). Supabase query `status='isActive'`.
- **Verify location (GPS)**
    - Google Maps Geolocation returns lat/lng/accuracy; server validates against PostGIS geofence (point+radius/polygon).
- **Map markers on campus**
    - Select a quest or treasure hunt and see info about it as well as a button to start or continue it
    - Google Maps JS API markers + InfoWindow; tap → detail sheet with Start/Continue.

### Quest Page

<img width="1071" height="3212" alt="Quests drawio" src="https://github.com/user-attachments/assets/0d98c1b1-5695-4730-b721-c4d5b6a70a9a" />

**Features and implementation notes**
- **Create a new quest (gated)**
    - Gate by achievement/role. Submit to admins→ moderator review → isActive.
- **View my in-progress**
    - `userquest` table and quest table; query by isCompleted + `step`.
- **Request hints/tips**
    - “Get Hint” → returns next ordered hint. Optional point cost → hintList.
- **“Complete Quest” button**
    - Calls server to verify location → mark `completed` → award points once.
- **Quest chains unlock clues**
    - Link quests to a  `step` index anCompleted is; completing one reveals the next clue and updates a simple progress bar (e.g., 2/5).
- **Help / FAQ**
    - In-app FAQ page with quick search and contextual “?” tooltips on key screens.
- **Submit answers or images**
    - Text: normalize input (trim/case/diacritics), regex or list matching, attempt limits. Submitted response compared to Answer field.
    - Images: upload to Storage with type/size checks; attach to the quest step; optional auto-check or moderator review.
- **Badges & collectibles**
    - On treasure-hunt or quest completion, award a badge/collectible, record once per user, show in Profile and feed a points/ledger update.

# Sprint 3

### Leaderboard

**Features and implementation notes**

- Weekly rankings
    - Display leaderboard sorted by total points earned this week.
    - Store user scores in backend.
    - Use leaderboard component with sorting and filtering
- Personal rank, score, and progress
    - Show each student their own rank, total score, progress bars.
    - Use API to return student’s rank compared to other students.
    - Highlight student row in the leaderboard (visual feature).
- Private groups
    - Allow switching between global leaderboard, and private leaderboards.
    - Implement queries for different leaderboards.

### Admin Dashboard

<img width="1071" height="4953" alt="AdminDashboard drawio" src="https://github.com/user-attachments/assets/7cab4ca4-29ee-416d-91a7-42d028edf2e0" />


**Features and implementation notes**

- Quest and Treasure Hunt Management
    - Create, update and delete quests/hunts in a admin panel.
    - API routes with role-based auth.
    - Tables for quests, hunts and relations between both.
    - Allow admins to make timed quests. Have timestamps in database, or date picker.
- Hints Management
    - Add/Remove hints for quests.
    - Form inputs in editor with add/remove hint buttons.
- Validation of quest details
    - Validate inputs before saving.
    - Using Express.js for validation, and frontend components.
- Add a tab control with different sections in the admin dashboard. Only admins see this admin dashboard.

# Sprint 4

**Feature and implementation notes**

- **Reporting issues with quests**
    - Add a “Report issue” button on quest detail/completion view.
- **Quest completion summaries over time periods**
- **Promoting a user to admin**
    - Community votes
    - Leaderboards
- **Time-limited quests**
    - Add `start_at` and `end_at` to `quests`.
    - Visibility and completion allowed only within the active window.