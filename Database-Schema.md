# Database Schema Documentation

## Entity-Relationship Diagram (ERD)

<img  alt="supabase-schema-pnqidfbfwiwsieysgowz" src="https://github.com/user-attachments/assets/d37135f1-b311-4cc9-8a7a-73e093d0e935" />
<img  alt="supabase-schema-pnqidfbfwiwsieysgowz (1)" src="https://github.com/user-attachments/assets/44ecc181-c290-421c-95d2-892e0cda14cf" />
<img alt="supabase-schema-pnqidfbfwiwsieysgowz (2)" src="https://github.com/user-attachments/assets/bad355a2-e1d8-44b4-8710-7d763bcde88a" />
<img  alt="supabase-schema-pnqidfbfwiwsieysgowz (3)" src="https://github.com/user-attachments/assets/43856f12-17e5-48bd-9a11-6387bce3b7e8" />

---


## Overview

The Wits Quest database is designed to support a **quest-based gamification system** where users can participate in quests, hunts, and quizzes, earn collectibles, join public or private leaderboards, and track their progress over time.

## Key Entities

- **Users**: Tracked via `auth.users`, extended with `userData`, and linked to inventories, quests, hunts, and leaderboards.
- **Collectibles**: Items that can be earned or awarded to users.
- **Quests**: Missions or challenges users can complete, linked optionally to a collectible, hunt, quiz, and location.
- **Hunts**: Sub-tasks or riddles within quests.
- **Quizzes**: Question banks supporting multiple-choice and text answers.
- **User Inventory**: Tracks collectibles earned by each user.
- **User Quests**: Tracks a user’s progress on quests.
- **User Hunts**: Tracks a user’s hunt participation with timing and completion.
- **Leaderboards**: Maintain points and rankings per user for specific periods.
- **Private Leaderboards**: User-created leaderboards with invite codes and member management.
- **Locations**: Geographical points associated with quests.
- **Backup Tables**: Historical copies of private leaderboards and members.

## Relationships

- `quests.collectibleId → collectibles.id`  
- `quests.createdBy → auth.users.id`  
- `quests.locationId → locations.id`  
- `quests.huntId → hunts.id`  
- `quests.quizId → quizzes.id`  
- `userInventory.userId → auth.users.id`  
- `userInventory.collectibleId → collectibles.id`  
- `userQuests.userId → auth.users.id`  
- `userQuests.questId → quests.id`  
- `userHunts.userId → auth.users.id`  
- `userHunts.huntId → hunts.id`  
- `leaderboard.userId → auth.users.id`  
- `private_leaderboards.ownerUserId → auth.users.id`  
- `private_leaderboard_members.userId → auth.users.id`  
- `private_leaderboard_members.leaderboardId → private_leaderboards.id`  
- `userData.userId → auth.users.id`

#### Justification
- 3NF with pragmatic edges: Core entities are cleanly normalized (Users, Quests, Collectibles, Locations) with relationship tables (userInventory, userQuests) to avoid duplication and enable analytics.

- Clear access patterns:

        - Read-heavy paths (quests, collectibles, leaderboard) are flat and index-friendly.

        - Write paths (completions, awards) are append-style for durability and auditing.

- Gamification fit: Explicit pointsAchievable, userInventory, and time-boxed leaderboard support badges + points + periodic competitions.

- Geo-capability: locations keeps geospatial concerns isolated and upgradable (PostGIS later without redesign).

- Operational resilience: Temporal fields (createdAt, earnedAt, completedAt, leaderboard period fields) preserve historical truth even if rules change.

## Database Normalization and Best Practices

The Wits Quest database was designed according to **relational database normalization principles** to ensure data integrity, reduce redundancy, and support efficient queries across all gameplay and administrative modules.

### Normalization

The schema follows **Third Normal Form (3NF)**, with each table representing a distinct entity or relationship:

- **Core entities** such as `users`, `quests`, `collectibles`, and `locations` store independent data with unique primary keys.  
- **Linking tables** like `userQuests`, `userHunts`, and `userInventory` establish many-to-many relationships between core entities without duplicating data.  
- **Reference integrity** is maintained through explicit foreign key constraints (e.g., `quests.collectibleId → collectibles.id`), ensuring consistent data joins and clean deletion cascades.

This design minimizes data duplication and simplifies maintenance — for example, collectible details are stored once in `collectibles` and referenced wherever needed, rather than repeated across quests or inventories.

### Design Best Practices

The schema adheres to several key **PostgreSQL and Supabase best practices**:

- **Referential Integrity:**  
  Every relationship uses foreign key constraints to enforce valid references between tables.  
  This prevents orphaned records and ensures data consistency throughout the system.

- **Separation of Concerns:**  
  Authentication data is managed by Supabase’s `auth.users` table, while extended user information (e.g., moderator status) resides in `userData`.  
  This protects vendor-managed schemas and simplifies future migrations or upgrades.

- **Indexing and Query Performance:**  
  Primary keys are defined for all tables, with indexes added on high-frequency search fields (e.g., `userId`, `questId`, `collectibleId`).  
  Read-heavy tables such as `leaderboard` and `collectibles` are optimized for fast queries, while write-heavy tables like `userInventory` use append-only patterns to preserve event history.

- **Scalability and Extensibility:**  
  The schema is modular, allowing new entities (e.g., badges, events, or item rarity tiers) to be added without major redesign.  
  Each entity uses timestamp fields (`createdAt`, `completedAt`, `earnedAt`) to maintain temporal accuracy for future analytics and auditing.

- **Geospatial Readiness:**  
  The `locations` table is isolated to handle all coordinates and radius data, allowing future integration with PostGIS for campus-wide mapping and spatial queries.

- **Security and Access Control:**  
  Row Level Security (RLS) policies restrict access to user-owned data.  
  For example, players can view only their own quest progress or collectibles, while moderators have controlled access to administrative tables such as `leaderboards` and `locations`.

## Data Dictionary: Table Definitions

### Table: `collectibles`
**Purpose:** Stores collectible items that users can earn.
**Primary Key:** `id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | — | Unique identifier for each collectible. |
| createdAt | timestamp with time zone | NOT NULL | now() | Timestamp of creation. |
| name | text | NULL | — | Name of the collectible. |
| description | text | NULL | — | Description of the collectible. |
| imageUrl | text | NULL | — | URL of the collectible’s image. |

#### Justification
- Normalization & reuse: Keeps badge/item definitions in one place; avoids duplication across quests and inventories.

- Future-proofing: imageUrl + free-text fields let you change art/wording without schema changes; easy to add rarity/tags later.

- Performance: Frequently read, rarely written → simple PK (id) is fast; add index on name if you’ll search by name.
---
### Table: `hunts`
**Purpose:** Stores individual hunts/questions linked to quests.
**Primary Key:** `id`
**Foreign Key:** `questId → quests.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique identifier for the hunt. |
| created_at | timestamp with time zone | NOT NULL | now() | Timestamp of creation. |
| questId | bigint | NULL | — | Quest this hunt belongs to. |
| name | text | NULL | — | Name of the hunt. |
| description | text | NULL | — | Description of the hunt. (Typo in original) |
| question | text | NULL | — | Hunt’s question. |
| answer | text | NULL | — | Expected answer to the hunt. |
| timeLimit | bigint | NULL | — | Time limit in seconds for the hunt. |

#### Justification
- Modularity: Decouples question/answer units from quests, so one quest can have many steps.

- Sequencing & timing: timeLimit (per hunt) supports varied difficulty/time-boxed steps.

- Clean FK: questId drives cascade (optional) and simplifies retrieval WHERE questId = ?.
---
### Table: `quizzes`
**Purpose:** Question bank for quests.  
**Primary Key:** `id`

| Column | Type | Description |
|--------|------|-------------|
| id | int | PK, auto sequence |
| questionText | text | Question text |
| questionType | text | Either `mcq` or `text` |
| options | jsonb | MCQ options |
| correctAnswer | text | Correct answer |

#### Justification
- Structured learning: Decouples questions into a reusable bank instead of embedding directly in quests.  
- Flexibility: Supports both multiple-choice and text-based answers.  
- Extensibility: JSONB for options allows rich question formats without schema changes.  

---
### Table: `leaderboard`
**Purpose:** Tracks user points and ranks per period.
**Primary Key:** `(id, userId)`
**Foreign Key:** `userId → auth.users.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique leaderboard entry ID. |
| userId | uuid | NOT NULL | — | User ID from `auth.users`. |
| periodType | text | NOT NULL | — | Type of leaderboard period. |
| periodStart | timestamp without time zone | NULL | — | Start timestamp of the period. |
| periodEnd | timestamp without time zone | NULL | — | End timestamp of the period. |
| points | bigint | NULL | — | Points earned by the user. |

#### Justification
- Temporal rankings: periodType + periodStart/periodEnd model weekly/monthly/yearly boards without new tables.
---
### Table: `private_leaderboards`
**Purpose:** Custom leaderboards with invite codes.  
**Primary Key:** `id`

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | PK, default gen_random_uuid() |
| ownerUserId | uuid | FK → auth.users |
| name | text | Leaderboard name |
| inviteCode | text | Auto-generated short code |
| description | text | Optional |
| coverImage | text | Optional image |
| periodType | text | e.g., weekly/monthly/yearly |
| periodStart | timestamp with tz | Period start |
| periodEnd | timestamp with tz | Period end |
| isActive | boolean | Status |
| createdAt | timestamp with tz | Creation time |

#### Justification
- Social gamification: Lets users create their own boards with friends/teams.  
- Security: `inviteCode` prevents random access to leaderboards.  
- Temporal competition: Same design as global leaderboard but scoped to a group.  

---

### Table: `private_leaderboard_members`
**Purpose:** Membership of private leaderboards.  
**Primary Key:** `id`

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | PK |
| leaderboardId | uuid | FK → private_leaderboards |
| userId | uuid | FK → auth.users |
| role | text | Default: `member` |
| joinedAt | timestamp with tz | When joined |

#### Justification
- Role management: Supports different permissions (`member`, `admin`, etc.).  
- Historical integrity: `joinedAt` keeps a timeline of participation.  
- Clean separation: Each membership links a single user to a specific leaderboard.  

---
### Table: `locations`
**Purpose:** Stores locations associated with quests.
**Primary Key:** `id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique location ID. |
| name | text | NOT NULL | — | Location name. |
| latitude | double precision | NULL | — | Latitude of location. |
| longitude | double precision | NULL | — | Longitude of location. |
| radius | double precision | NULL | — | Radius for geofencing. |

### Justification
- Geofencing-ready: Explicit latitude/longitude/radius fits point-in-circle checks on the client or via DB extensions.

- Reusability: Multiple quests can share a location (campus landmarks) → reduces duplication.
---
### Table: `quests`
**Purpose:** Stores quests with optional location and collectible.
**Primary Key:** `id`
**Foreign Keys:** `collectibleId → collectibles.id`, `createdBy → auth.users.id`, `locationId → locations.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique quest ID. |
| createdAt | timestamp with time zone | NOT NULL | now() AT TIME ZONE 'utc' | Creation timestamp. |
| name | text | NOT NULL | — | Quest name. |
| description | text | NULL | — | Description of the quest. |
| collectibleId | bigint | NULL | — | Optional collectible awarded. |
| createdBy | uuid | NULL | — | Creator user ID. |
| locationId | bigint | NULL | — | Optional location. |
| pointsAchievable | bigint | NULL | — | Max points for quest. |
| isActive | boolean | NULL | — | Indicates if quest is active. |
| hasHunt? | boolean | NULL | false | Indicates if quest has hunts. |

#### Justification
- Composability: Optional collectibleId and locationId allow pure Q&A quests, location-only quests, or mixed hunts.
---
### Table: `userData`
**Purpose:** Stores additional user info including moderator status.
**Primary Key:** `userId`
**Foreign Key:** `userId → auth.users.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| created_at | timestamp with time zone | NOT NULL | now() | Timestamp of creation. |
| isModerator | boolean | NULL | — | Indicates if user is moderator. |
| email | text | NULL | — | User email address. |
| userId | uuid | NOT NULL | — | User ID from `auth.users`. |

#### Justification
- Separation of concerns: Extends auth.users without modifying the auth schema; keeps auth vendor upgrades safe.

- Authorization: isModerator is the keystone for RLS policies and admin UX toggles.

- PII minimization: Only stores what you need (email for convenience); profile extras can be added safely over time.
---
### Table: `userInventory`
**Purpose:** Tracks collectibles earned by users.
**Primary Key:** `id`
**Foreign Keys:** `userId → auth.users.id`, `collectibleId → collectibles.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique inventory entry ID. |
| userId | uuid | NOT NULL | — | User who earned collectible. |
| collectibleId | bigint | NOT NULL | — | Collected item. |
| earnedAt | timestamp with time zone | NOT NULL | — | Timestamp when collectible was earned. |

#### Justification
- Event-style history: One row per award keeps an audit trail (earnedAt)—great for achievements, dispute resolution, analytics.

- Integrity: FKs ensure only valid users/collectibles; consider a unique constraint on (userId, collectibleId) if each item should be unique (badges) rather than stackable (coins).
---
### Table: `userQuests`
**Purpose:** Tracks users’ quest progress.
**Primary Key:** `id`
**Foreign Keys:** `userId → auth.users.id`, `questId → quests.id`

| Column Name | Data Type | Nullability | Default | Description |
|-------------|-----------|------------|---------|-------------|
| id | bigint | NOT NULL | GENERATED ALWAYS AS IDENTITY | Unique user quest entry ID. |
| userId | uuid | NULL | — | User participating in quest. |
| questId | bigint | NULL | — | Associated quest ID. |
| step | text | NULL | — | Current quest step. |
| isComplete | boolean | NULL | — | Whether user completed quest. |
| completedAt | timestamp without time zone | NULL | — | Timestamp of completion. |

#### Justification
- Progress tracking: Stores step, isComplete, completedAt—minimal but sufficient for UIs and analytics.

- Multiplicity: Allows multiple users on the same quest; add unique (userId, questId) if only one active instance is allowed per user.
---
### Table: `userHunts`
**Purpose:** Tracks hunts a user participates in.  
**Primary Key:** `id`

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Identity PK |
| userId | uuid | FK → auth.users |
| huntId | bigint | FK → hunts |
| startedAt | timestamp with tz | Start time |
| timeLimit | int | Time limit |
| isComplete | boolean | Default `false` |
| completedAt | timestamp with tz | Completion time |
| isActive | boolean | Default `false` |
| closingAt | timestamp with tz | When closed |

#### Justification
- Time tracking: Supports countdown-based challenges (important for real hunts).  
- Statefulness: Tracks active/complete status for gameplay logic.  
- Analytics: Enables measurement of completion rates and time-to-complete metrics.  
