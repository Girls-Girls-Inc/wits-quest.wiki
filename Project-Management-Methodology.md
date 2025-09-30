# Project Management Methodology

## Flexible Scrum

After working with Scrum on a previous project, we decided to employ a more flexible [Scrum](https://matthijsz.medium.com/alternatives-to-endless-scrum-6d2310a86bde) methodology as a similar alternative.

This flexible methodology is very similar to the original Scrum methodology but with some caveats. It allows for fewer daily Scrum meetings. We found that the daily scrums required in the original Scrum Methodology were not condusive to our study schedules. Meeting everyday when another project or test was due, often ended up in meaningless meetings where nothing was achieved. Meetings ended with many team members stating 'No updates'. The more flexible Scrum approach will allow us to meet once every 2 or so days. Given the pace of our previous project we expect to meet around 3-4 times a week. 

In my personal experience interning at a Software Company, I have found that this methodology of Non Stand-Up days was employed depending on the Project Manager's judgement.

With tools like Github Projects we have found the daily standups become somewhat unneccessary. Any small tasks we may have completed on a Non Stand-up day will be reflected on Github Projects. I found this was a generally recognised trend, with some companies like [37Signals](https://37signals.com/podcast/how-we-work-fewer-meetings-more-check-ins/), [Buffer](https://buffer.com/resources/asynchronous-meetings/), and [Zapier](https://geekbot.com/blog/how-to-save-time-on-daily-standup-meetings-zapier-story/) opting for management tools over daily scrums. [It’s Time to Kill the Daily Stand-Up Meeting](https://builtin.com/articles/replace-daily-stand-ups)

The flexible Scrum Methodology will still employ Sprint planning, Sprint Review, and Sprint Retrospective.

* Sprint Planning: At the beginning of each Sprint we will plan the user stories we intend on completing, move tasks into the backlog, and set up when we intend to do our standup meetings.

* Sprint Review: During Sprint Review we will meet with our client (our tutor) to show them our work and discuss any changes they'd like to make.

* Sprint Retrospective: We will continue to employ the Sprint Retrospective as we found it allowed us to discuss any frustrations or issues that team members encountered throughout the Sprint.

## Sprint 1

### Pre-Sprint meeting notes:
Scrum Leader: Lily

**Task Assignments:**

- Clare: Treasure hunt game mechanics
- Sefora: Location Quest idea/mechanics
- Kayish: Collectibles/badges, Add old components
- JD: Leaderboard mechanics
- Lily: Supabase

### Summary of Daily Sprints:

#### **Scrum 1 — 7 Aug**

- Clare: Linter configured and running; next up: enable PR checks/workflow.

- Kayisha: Basic UI + routing scaffolded; Login UI done; badges game mechanics added; plans UI cleanup.

- Lily: Researched Supabase; starting implementation today.

- Sephora: Azure environment set up with first deployment; plans to create DB tables and user profiles.

- Jedidiah (JD): Leaderboard logic implemented (Duolingo-style: streaks/points; penalties for wrong location/pinging/abandoning mid-quest); will set up testing.

#### **Scrum 2 — 9 Aug**

- Clare: Linter configured; PR workflow set up.

- Kayisha: Initial UI + routing; Login UI; badges game mechanics; planned UI cleanup, homepage/login/signup revamp; icon packages research.

- Lily: Researched Supabase; password Signup/Signin done; planned Google Sign-In.

- Sephora: Azure setup + first deployment; planned DB tables and profiles.

- Jedidiah (JD): Leaderboard logic (Duolingo-style: streaks/points; penalties for wrong location/abandoning); planned testing setup, task generation, quest prompt engineering; tech-stack docs.

- Team: Move user stories to GitHub Projects/Actions; CI set for Monday.

#### **Scrum 3 — 11 Aug**

- Kayisha: Tackling mobile UI; targets: User Requirements; Design & Development Plan.

- Lily: Handles duplicate signup & forgot-password; contributes to Dev Methodology + D&D Plan.

- JD: Creating test files; contributes to Tech Stack + D&D Plan.

- Sephora: Tables + profile editing; new auth table & migrate users; Git Methodology.

- Clare: Most Wiki/Tech-Stack documentation completed.

#### **Scrum 4 — 13 Aug**

- UI/Assets: Switched assets to Jozy context; added gradient buttons.

#### **Scrum 5 — 15 Aug**

- JD: Backend work in progress; drafting D&D Plan.

- Kayisha: Password reset UI; starting Dashboard; ongoing UI polish.

- Lily: Finishing Development Guide; Google Sign-In completed; cleaned env handling; updated Supabase creds.

- Clare: Planning doc; Tech-Stack doc finished; adding evidence for Git Methodology.

- Sephora: Git Methodology doc; fixed email edit; continues tables/profiles.

### Stakeholder Interaction
<img src="https://github.com/user-attachments/assets/957f4e11-cbbd-43cb-a1e4-e40a36835959" />


## Sprint 2

### Sprint Planning (Aug 21, 2025)

- Roles & admin: Scrum Master = Lily.

#### **Initial assignments**

- Kayisha: Quest page UI + display of quests

- Lily: Sign-in/Sign-up testing; Map/Location tracking

- Clare: Leaderboard

- Sephora: Quest creation page; Admin dashboard

- JD: Leaderboard

- Testing plan: Everyone to test. Frontend tests in src/; backend tests for controllers, routes, models.

- Decisions: Document & justify all third-party code.

#### **Scrum 1 - 23 Aug**

*Done*

- Clare: Leaderboard + backend tests

- JD: Leaderboard + backend tests

- Lily: Basic map display

_Next_

- Lily: Add location pins

- Kayisha: Leaderboard page styling; Quest-creation UI

- Sephora: Quest-creation functionality

- Notes: Continue adding items to GitHub Project; keep third-party notes current.

#### **Scrum 2 - 27 Aug**

*Done*

- Kayisha: Styled leaderboard; starting quests

- Clare: Maintenance; Collectables API (in progress)

- JD: Maintenance; Collectables API; finish leaderboard testing

- Sephora: Admin dashboard UI; next—location + quest-creation functionality

- Lily: (No update) Next—load quest coordinates

- Meeting: Meet with Yurisha for other team API at 20:00.

- Third-party: Everyone contributes docs; prepare to merge changes.

#### **Scrum 3 - 28 Aug**

*Done*

- Clare: Collectibles CRUD API working; started exploring UI to display collectibles.

- JD: Backend leaderboard tests done; began collectibles backend testing.

- Sefora: Implemented quest & location creation; created admin branch (push pending).

- Kayisha: Restyled leaderboard (fixed pull issues); updated leaderboard controller to include username.

- Lily: No update tonight.

*Next*

- Clare: Build collectibles display UI (cards/grid) and wire to API.

- JD: Finish collectibles backend tests; start frontend testing after latest merges.

- Sefora: Implement “make moderator” functionality; push admin branch.

- Kayisha: Continue leaderboard/UI polish; verify controller output in UI.

- Lily: Resume tasks as scheduled (map/location or backend as per plan).

#### **Scrum 4 - 29th Aug**

*Done*

- Clare: Collectables API and UI; wrote Third-Party Code docs

- JD: Finished collectables; some testing

- Sephora: Admin dashboard fully functional (Admin privileges visible by scrolling to far right)

- Kayisha: Fixed Google toast firing pre-login; styled NavBar; improved mobile leaderboard styling

- Lily: Added quest markers to map; testing for sign-in/sign-up, profile, components; wrote README, User Requirements, API docs

*Next*

- Kayisha: Start quests feature implementation

- Sephora: Wire up remaining quest-creation functionality (if any gaps)

- Lily: Continue map/location work (pins → coordinates → loading flows)

- Merge & QA: Merge third-party/doc changes; expand frontend and backend test coverage per Testing plan.

#### **Scrum 5 - 31 Aug**

*Done*

- Lily: “Add to quest” button in map.jsx; quest completion flow; badges on completion; pushed to prod.

- Kayisha: Styled Quest & Map pages; Profile “button” page; Dashboard UI tweaks; Google box scales.

- Sefora: Started Profile page UI.

- JD: Additional testing; researching test types; set up deeper Codecov analytics (beyond badge).

- Clare: Fixed Leaderboard; began ARIA label pass; added meeting minutes & proof-of-implementation to docs; documented Yurisha sync; added guard to prevent quest duplication.

*Next*

- Lily: Continue backend API work; location flows polish.

- Kayisha: Further Dashboard/UI polish; improve Map UX; continue Profile page.

- Sefora: Finish Profile UI; proceed with schema docs + deployment notes.

- JD: Leaderboard widget on Dashboard; draft Testing docs with examples + coverage targets.

- Clare: Complete ARIA labels; finish API docs; expand testing docs.

#### **Scrum 6 - 1 Sept**

*Done*

- Kayisha: Styled Quest & Map pages; built Profile “button” page; refined Dashboard UI; adjusted Google box scaling.

- Clare: Fixed leaderboard issues; began ARIA label review; added meeting minutes & proof of implementation to docs; documented Yurisha meeting; added guard against quest duplication.

- Lily: Implemented “Add to quest” button in map.jsx; quest completion flow finished; badges awarded on completion; changes pushed to production.

- JD: Conducted testing; researched advanced testing methods; integrated more detailed Codecov analytics (beyond the badge).

- Sefora: Began Profile page UI implementation.

*Next*

- Kayisha: Continue Dashboard/UI polish; improve Map UX; expand Profile page work.

- Clare: Complete ARIA label updates; finish API documentation; extend testing documentation.

- Lily: Continue backend API/location work; polish map & quest flows.

- JD: Add leaderboard widget to Dashboard; draft Testing documentation with examples and coverage targets.

- Sefora: Finish Profile UI; prepare schema docs and deployment notes.

### Stakeholder Interaction
<img src="https://github.com/user-attachments/assets/ea26963c-94e6-44c7-bbce-6c9ce967c9af" />


**Meeting Minutes - 1 Sept**:

*Purpose*

- Gather team feedback on current UX, rewards, and cross-team collaboration.

*Action Items*
- Fix leaderboard display.
- Improve profile page layout (avoid login look), add profile picture.
- Brainstorm ideas from other sites and document options for profile page.
- Source a powerlines with sunset image for use as badge or banner.
- PDF: “Interaction with Other Team” (includes meeting minutes + communication log).


## Sprint 3

### Sprint Planning (Sept 3, 2025)

Roles & admin: Scrum Masters = JD + Kayisha.
Kayisha to add items to GitHub Project.

Testing: Clare + JD to handle frontend tests. Everyone contributes.

Decisions:

Colour contrast / accessibility review.

Verify map API issues; sessions required for maps/quests.

Toast colours (green/red).

Bearer token handling in docs & app.

Super admin implemented.

Automate tests on push to branch.

Document & link bugs to commits.

Third-party docs: Google API, Codex, Lighthouse.

**Scrum 1 – 3 Sept**

Done

Kayisha: Colour contrast check + UI toasts.

Lily: Fixed map API/geolocation (desktop), super admin, bearer token copy, high-level API descriptions, Google API docs.

Sephora: Started fixing “Make moderator” bug.

Clare + JD: Set up test framework, ensured frontend mocking works.

Next

Kayisha: Mobile scaling + UI polish.

Lily: Investigate “verify before” flows; copy bearer token in app.

Clare + JD: Merge dev branch; continue frontend testing.

Sephora: Debug RLS issue for “Make moderator.”

**Scrum 2 – 7 Sept**

Done

JD: Fixed version conflicts in tests.

Clare: Started RLS policies + external API integration.

Lily: Testing quest details; updated Lighthouse URLs.

Sephora: Added CRUD for hunts linked to quests; fixed “Make Admin.”

Kayisha: Added map logo to Quests page.

Next

JD: Private leaderboard implementation.

Clare: External APIs + finish RLS policies.

Lily: QuestDetails enhancements (map riddles, pictures).

Sephora: Finish Hunts functionality.

Kayisha: Fix Navbar + restyle dashboard.

**Scrum 3 – 12 Sept**

Done

Clare: RLS complete; started external API integration; meeting with external team.

JD: Private leaderboard backend mostly working.

Lily: Display route changes; QuestDetails + map testing; recommends OpenAI Codex.

Sephora: Added CRUD for hunts.

Next

Clare: Debug external API integration; continue tests.

JD: Fix leaderboard rollover + weekly refresh.

Lily: Add riddles/pics to QuestDetails.

Sephora: Finish hunts + tests.

Kayisha: Dashboard styling + mobile fixes.

**Scrum 4 – 16 Sept**

Done

JD: Private leaderboard UI done.

Lily: Testing for quests.jsx; Lighthouse improvements.

Clare: Finished RLS + started integrating thrifStores external API.

Sephora: Worked on hunts + admin page tests.

Next

JD: Implement leaderboard codes + testing docs.

Lily: Add Sessions; continue performance testing.

Clare: Debug API with Muscle Mommies; continue external API work.

Sephora: Finish Hunts + resolve test errors.

**Scrum 5 – 18 Sept**

Done

Lily: Added sessions for maps/quests (guest access); fixed settings tests + leaderboard.

Clare: External API integration; collectibles refresh API every 5 mins.

JD: Backend CRUD for private leaderboard; RLS issues pending.

Next

Lily: Implement QR codes for quests.

Clare: Write docs for security + external APIs.

JD: Finalize backend + create test files.

Kayisha: Popup fixes + scaling.

**Scrum 6 – 21 Sept**

Done

Kayisha: Added logout button, quest popup, bigger tabs, admin dashboard scaling.

Clare: Leaderboard fix (propagation + badges).

Lily: Quiz creation/management flows.

JD: Private leaderboard working end-to-end.

Sephora: Hunts CRUD in progress.

Next

Kayisha: UI polish for leaderboards + quest details.

Clare: Limit external API data to Wits campus; add security brief.

Lily: Performance improvements + testing; update user docs.

JD: Testing private leaderboards + automated test docs.

Sephora: Finish hunts + add tests.

Improvements

Add security alerts for off-campus sites (or badge system).

Add tutorials, onboarding guides, and rules page.

Remove toast for page loads (replace with animation).

Security

NPM Debug + TinyColour dependencies reviewed.

GitHub Security setup (Lily).

Clare + JD to review dependency security.

**Scrum 7 – 29 Sept**

Done

Overall testing coverage at ~80%.

All core features implemented across frontend and backend.

Documentation assignments made (security, APIs, testing, user guides).


### Stakeholder Interaction

We met with our stakeholder during every weekly SDP lab

<img width="1246" height="537" alt="image" src="https://github.com/user-attachments/assets/eaf402d9-603c-4a48-b8ec-d5d73833ef25" />

#### Minutes
Attendees: Clare, JD, Lily, Lebohang

Sick: Kayisha, Sephora

- Make external API only keep locations in Wits
- He really like the new Admin Dashboard + Sessions +  Private Leaderboard
- Makes quizzes/riddles instead of QR codes
- Further improvements for group report: QR codes and AI vision



