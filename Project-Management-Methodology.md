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
[Sprint 1 Docs](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Project-Management-Methodology:-Sprint-1)

## Sprint 2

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



