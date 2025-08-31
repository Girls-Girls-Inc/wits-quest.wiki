# Database Schema Documentation

## Entity-Relationship Diagram (ERD)

<img width="1538" height="836" alt="supabase-schema-pnqidfbfwiwsieysgowz" src="https://github.com/user-attachments/assets/bd72e843-6a7d-44be-8fca-1e7df92feb54" />

## Overview 

The Wits Quest database is designed to support a **quest-based gamification system** for users, where users can participate in quests, earn collectibles, and track their progress and leaderboard rankings.

## Key Entities

- **Users**: Tracked via `auth.users`, extended with `userData`, and linked to inventories and quests.
- **Collectibles**: Items that can be earned or awarded to users.
- **Quests**: Missions or challenges users can complete, linked to a collectible and a location.
- **Hunts**: Specific tasks within quests, containing questions and answers.
- **User Inventory**: Tracks collectibles earned by each user.
- **User Quests**: Tracks a user’s progress on quests.
- **Leaderboard**: Maintains points and rankings per user for specific periods.
- **Locations**: Geographical points associated with quests.

## Relationships

- A **quest** has a designated **collectible** associated with it and occurs at a **location**.
- A **hunt** belongs to a quest.
- Users can **earn collectibles**, tracked in `userInventory`.
- Users **participate in quests**, tracked in `userQuests`.
- Points are aggregated in the **leaderboard** for users over periods.

<br>

- `quests.collectibleId → collectibles.id` 
- `quests.createdBy → auth.users.id` 
- `quests.locationId → locations.id` 
- `hunts.questId → quests.id`
- `userInventory.userId → auth.users.id`
- `userInventory.collectibleId → collectibles.id`
- `userQuests.userId → auth.users.id`
- `userQuests.questId → quests.id`
- `leaderboard.userId → auth.users.id`
- `userData.userId → auth.users.id`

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
| decription | text | NULL | — | Description of the hunt. (Typo in original) |
| question | text | NULL | — | Hunt’s question. |
| answer | text | NULL | — | Expected answer to the hunt. |
| timeLimit | bigint | NULL | — | Time limit in seconds for the hunt. |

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
| rank | bigint | NULL | — | User’s rank for the period. |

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


