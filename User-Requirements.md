| **Page / Feature** | **User Requirement** |
| --- | --- |
| Profile | As a user or moderator, I can create an account using third-party or first party. |
|  | As a user or moderator, I can update my profile image and name. |
|  | As a user or moderator, I can update my email or password. |
| **Quests + Campus Map** | As a user, I can view all quests and treasure hunts available to be completed. |
|  | As a user, I can view my in-progress quests and treasure hunts. |
|  | As a user, I can create a new quest after achieving a certain accomplishment. |
|  | As a system, I can verify user’s location using GPS to confirm quest progress. |
|  | As a user, I can see quests as markers on the campus map to select and get details. |
|  | As a user, I can use a “Complete Quest” button to verify my location and complete quests. |
|  | As a user, I can solve quests that contain riddles and quizzes. |
| **Profile & Inventory** | As a user, I can view completed quests and earned collectibles in my profile. |
|  | As a user, I can track milestones I have achieved. |
| **Treasure Hunts** | As a user, I can unlock special treasure hunts by completing certain quests. |
| | As a user, I can attempt time-limited treasure hunts that expire after a set duration. |
| | As a user, I can earn exclusive badges or collectibles for completing time-limited treasure hunts. |
| **Leaderboard** | As a user, I can view rankings to compete with others. |
|  | As a user, I can toggle to view friend or private group leaderboards. |
| **Moderator Panel** | As a moderator, I can create, update, and delete quests and treasure hunts to manage content. |
|  | As a moderator, I can validate quest details like location and rewards. |
|  | As a moderator, I can schedule the start and end dates for treasure hunts. |
|  | As a moderator, I can report or block users and check flagged activity in the database. |
|  | As a moderator, I can promote a regular user to moderator. |
| **Backend APIs** | As a developer, I can use APIs to CRUD quests, collectibles, leaderboards, and location verifications. |


### Dropped Features and Rationale

The following features from the original requirements were removed or simplified during development to align with project scope, time constraints, and relevance to the core gameplay experience.

- **Account Archiving**  
  Removed as it is not a standard feature in typical gamified campus applications and offered little gameplay or user value.  

- **Friends, Chat, and Viewing Other Profiles**  
  Excluded due to high implementation complexity and limited time. Social features were deprioritized in favor of core quest and leaderboard systems.  

- **Quest Hints or Tips**  
  Dropped to maintain challenge and engagement. Providing hints reduced the difficulty and sense of achievement.  

- **Quest Ratings (Easy, Medium, Hard, etc.)**  
  Removed due to time constraints and limited impact on gameplay functionality.  

- **User Reporting System**  
  Not implemented separately because moderation can be handled directly through Supabase by administrators and developers.  

- **User Progress Tracking Dashboard (for admins)**  
  Deferred since implementing full tracking and analytics would exceed the current scope.  

- **Treasure Hunt Structure Change**  
  Simplified from multi-stage clue chains to single, time-limited hidden quests, making the system easier to manage and more aligned with event-based gameplay.
