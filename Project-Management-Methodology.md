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

- Clare- Treasure hunt game mechanics
- Sefora- Location Quest idea/mechanics
- Kayisha- Collectibles/badges, Add old components
- JD- Leaderboard mechanics
- Lily- Supabase

### Summary of Daily Sprints:

**Scrum 1 — 7 Aug**

Clare: Linter configured and running; next up: enable PR checks/workflow.

Kayisha: Basic UI + routing scaffolded; Login UI done; badges game mechanics added; plans UI cleanup.

Lily: Researched Supabase; starting implementation today.

Sephora: Azure environment set up with first deployment; plans to create DB tables and user profiles.

Jedidiah (JD): Leaderboard logic implemented (Duolingo-style: streaks/points; penalties for wrong location/pinging/abandoning mid-quest); will set up testing.

**Scrum 2 — 9 Aug**

Clare: Linter configured; PR workflow set up.

Kayisha: Initial UI + routing; Login UI; badges game mechanics; planned UI cleanup, homepage/login/signup revamp; icon packages research.

Lily: Researched Supabase; password Signup/Signin done; planned Google Sign-In.

Sephora: Azure setup + first deployment; planned DB tables and profiles.

Jedidiah (JD): Leaderboard logic (Duolingo-style: streaks/points; penalties for wrong location/abandoning); planned testing setup, task generation, quest prompt engineering; tech-stack docs.

Team: Move user stories to GitHub Projects/Actions; CI set for Monday.

**Scrum 3 — 11 Aug**

Kayisha: Tackling mobile UI; targets: User Requirements; Design & Development Plan.

Lily: Handles duplicate signup & forgot-password; contributes to Dev Methodology + D&D Plan.

JD: Creating test files; contributes to Tech Stack + D&D Plan.

Sephora: Tables + profile editing; new auth table & migrate users; Git Methodology.

Clare: Most Wiki/Tech-Stack documentation completed.

**Scrum 4 — 13 Aug**

UI/Assets: Switched assets to Jozy context; added gradient buttons.

**Scrum 5 — 15 Aug**

JD: Backend work in progress; drafting D&D Plan.

Kayisha: Password reset UI; starting Dashboard; ongoing UI polish.

Lily: Finishing Development Guide; Google Sign-In completed; cleaned env handling; updated Supabase creds.

Clare: Planning doc; Tech-Stack doc finished; adding evidence for Git Methodology.

Sephora: Git Methodology doc; fixed email edit; continues tables/profiles.

### Stakeholder Interaction
<img width="947" height="702" alt="image" src="https://github.com/user-attachments/assets/957f4e11-cbbd-43cb-a1e4-e40a36835959" />


## Sprint 2

### Sprint Planning (Aug 21, 2025)

Roles & admin: Scrum Master = Lily. Create/add issues to GitHub Project “Collectables tings.”

Initial assignments

Kayisha: Quest page UI + display of quests

Lily: Sign-in/Sign-up testing; Map/Location tracking

Clare: Leaderboard

Sephora: Quest creation page; Admin dashboard

JD: Leaderboard

Testing plan: Everyone to test. Frontend tests in src/; backend tests for controllers, routes, models.

Decisions: Document & justify all third-party code.

**Scrum 1 - 23 Aug**

Done

Clare: Leaderboard + backend tests

JD: Leaderboard + backend tests

Lily: Basic map display

Next

Lily: Add location pins

Kayisha: Leaderboard page styling; Quest-creation UI

Sephora: Quest-creation functionality

Notes: Continue adding items to GitHub Project; keep third-party notes current.

**Scrum 2 - 27 Aug**

Progress

Kayisha: Styled leaderboard; starting quests

Clare: Maintenance; Collectables API (in progress)

JD: Maintenance; Collectables API; finish leaderboard testing

Sephora: Admin dashboard UI; next—location + quest-creation functionality

Lily: (No update) Next—load quest coordinates

Meeting: Sync with Yurisha for other team API at 20:00.

Third-party: Everyone contributes docs; prepare to merge changes.

Leaderboard rule: Use a combination key to separate Weekly / Monthly / Yearly boards.

**Scrum 3 - 28 Aug**

Done / Progress

Clare: Collectibles CRUD API working; started exploring UI to display collectibles.

JD: Backend leaderboard tests done; began collectibles backend testing.

Sefora: Implemented quest & location creation; created admin branch (push pending).

Kayisha: Restyled leaderboard (fixed pull issues); updated leaderboard controller to include username.

Lily: No update tonight.

Next

Clare: Build collectibles display UI (cards/grid) and wire to API.

JD: Finish collectibles backend tests; start frontend testing after latest merges.

Sefora: Implement “make moderator” functionality; push admin branch.

Kayisha: Continue leaderboard/UI polish; verify controller output in UI.

Lily: Resume tasks as scheduled (map/location or backend as per plan).

**Scrum 4 - 29th Aug**

Done

Clare: Collectables API and UI; wrote Third-Party Code docs

JD: Finished collectables; some testing

Sephora: Admin dashboard fully functional (Admin privileges visible by scrolling to far right)

Kayisha: Fixed Google toast firing pre-login; styled NavBar; improved mobile leaderboard styling

Lily: Added quest markers to map; testing for sign-in/sign-up, profile, components; wrote README, User Requirements, API docs

Open/Next

Kayisha: Start quests feature implementation

Sephora: Wire up remaining quest-creation functionality (if any gaps)

Lily: Continue map/location work (pins → coordinates → loading flows)

Merge & QA: Merge third-party/doc changes; expand frontend and backend test coverage per Testing plan.

**Scrum 5 - 31 Aug**

Done

Lily: “Add to quest” button in map.jsx; quest completion flow; badges on completion; pushed to prod.

Kayisha: Styled Quest & Map pages; Profile “button” page; Dashboard UI tweaks; Google box scales.

Sefora: Started Profile page UI.

JD: Additional testing; researching test types; set up deeper Codecov analytics (beyond badge).

Clare: Fixed Leaderboard; began ARIA label pass; added meeting minutes & proof-of-implementation to docs; documented Yurisha sync; added guard to prevent quest duplication.

Next

Lily: Continue backend API work; location flows polish.

Kayisha: Further Dashboard/UI polish; improve Map UX; continue Profile page.

Sefora: Finish Profile UI; proceed with schema docs + deployment notes.

JD: Leaderboard widget on Dashboard; draft Testing docs with examples + coverage targets.

Clare: Complete ARIA labels; finish API docs; expand testing docs.

**Scrum 6 - 1 Sept**

Focus / Open Items

Roles & Admin: Scrum Master = Lily (unchanged). Keep adding issues to GitHub Project “Collectables tings.”

Docs & Process:

Database Schema Doc (owner: Sefora).

Deployment info (owner: Sefora).

API Docs (owner: Clare).

Testing Docs (owner: JD & Clare).

Continue Third-party Code justification log (everyone).

Frontend/UX:

Dashboard functions & styling (owner: Kayisha + JD for Leaderboard widget).

Profile page completion (owners: Kayisha, Sefora).

Map UI improvements & location-tracking polish (owner: Lily).

Email validation (owner: Kayisha).

QA & Coverage:

Expand FE tests in src/; BE tests for controllers/routes/models (everyone).

Publish Codecov trend/analytics in README & CI output (owner: JD).



### Stakeholder Interaction
<img width="1510" height="451" alt="image" src="https://github.com/user-attachments/assets/ea26963c-94e6-44c7-bbce-6c9ce967c9af" />


**Meeting Minutes - 1 Sept**:

Purpose

Gather team feedback on current UX, rewards, and cross-team collaboration.

Decisions / Direction

Post-quest engagement: Add Rankings—points + badges will work together as a reward system.

UI tweak: Change radius text color to red.

Cross-team record: Produce a PDF documenting interaction with the other team (meeting minutes + comms bundle).

Action Items

Rankings

Fix leaderboard display.

Fix adding points to leaderboard.

Profile page

Add guidance text (“You can change your email, name, or password here.”).

Improve profile page layout (avoid login look), add profile picture.

Benchmark ideas from other sites and document options.

Brainstorm UI/UX improvements.

Assets / Branding

Source a powerlines with sunset image for use as badge or banner.

Deliverables

PDF: “Interaction with Other Team” (includes meeting minutes + communication log).

UI Updates: Red radius text; enhanced profile page; corrected leaderboard visuals/points flow.

Asset: Powerlines-sunset image (licensed/attribution-ready).

**Proof of feedback implementation**

We moved the radius text on the maps page to the bottom as per request.

Before:

<img width="1503" height="788" alt="image" src="https://github.com/user-attachments/assets/cce815ba-3acf-46c7-841a-3aa935f5913d" />

After:

<img width="1093" height="817" alt="image" src="https://github.com/user-attachments/assets/9d0497a9-e655-45d8-9c0a-6aa204c8704a" />

We changed the profile page to match the UI suggestions made by stakeholder.

Before:

<img width="1407" height="724" alt="image" src="https://github.com/user-attachments/assets/a595362a-2fab-4313-a370-efece3d63469" />

After:

<img width="1436" height="706" alt="image" src="https://github.com/user-attachments/assets/7f4acdd3-b11f-468f-831c-9dd149adcd8b" />



