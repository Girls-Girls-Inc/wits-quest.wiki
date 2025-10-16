# WitsQuest API Documentation

**Base URL:**  
`https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net`

---

## Authentication

Most endpoints require a Bearer token (Supabase JWT) in the `Authorization` header:

```
Authorization: Bearer <your-access-token>
```

**How to copy your Bearer token:**

- Log in to the app.
- Open browser DevTools → Application → Local Storage → find `supabase.auth.token`.
- Expand and copy the `access_token` field.
- Paste into your API client (e.g., Postman, curl) in the Authorization header.

---

## Endpoints

### Collectibles

- **List all collectibles**
  - `GET /collectibles`
  - Returns a paginated list of collectibles. Supports search and pagination.
  - Query params: `search`, `limit`, `offset`
- **Get collectible by ID**
  - `GET /collectibles/:id`
  - Returns details for a specific collectible.
- **Create collectible**
  - `POST /collectibles`
  - Creates a new collectible. Requires authentication.
  - Body: `{ id, name, description?, imageUrl?, createdAt? }`
- **Update collectible**
  - `PATCH /collectibles/:id`
  - Updates collectible fields. Requires moderator privileges.
  - Body: `{ name?, description?, imageUrl? }`
- **Delete collectible**
  - `DELETE /collectibles/:id`
  - Deletes a collectible. Requires moderator privileges.
- **List collectibles for a user**
  - `GET /users/:userId/collectibles`
  - Lists collectibles owned by a user. Moderators can view any user.
- **Add collectible to user**
  - `POST /users/:userId/collectibles/:collectibleId`
  - Adds a collectible to a user's inventory. Requires authentication (moderator or self).
  - Body: `{ earnedAt? }`

---

### Quests

- **List all quests**
  - `GET /quests`
  - Returns all quests. Can filter by creator.
  - Query params: `createdBy`
- **Get quest by User ID**
  - `GET /quests/:id`
  - Returns details for a specific quest.
- **Create quest**
  - `POST /quests`
  - Creates a new quest. Requires authentication.
  - Body: `{ name, description, collectibleId, locationId, pointsAchievable, isActive?, createdBy }`
- **Update quest**
  - `PUT /quests/:id`
  - Updates a quest. Requires moderator privileges.
  - Body: `{ name?, description?, collectibleId?, locationId?, pointsAchievable?, isActive? }`
- **Delete quest**
  - `DELETE /quests/:id`
  - Deletes a quest. Requires moderator privileges.

#### User Quests

- **Add quest to current user**
  - `POST /user-quests`
  - Adds a quest to the current user's active quests. Requires authentication.
  - Body: `{ questId }`
- **List current user's quests**
  - `GET /user-quests`
  - Lists quests the current user is participating in.
- **Mark quest as complete**
  - `POST /user-quests/:id/complete`
  - Marks a user quest as complete and awards points. Requires authentication.
  - Body: `{ questId }`

---

### Users

- **List all users**
  - `GET /users`
  - Returns all users.
- **Get user by ID**
  - `GET /users/:id`
  - Returns details for a specific user.
- **Update user**
  - `PATCH /users/:id`
  - Updates user fields (e.g., moderator status). Requires authentication (moderator for isModerator).
  - Body: `{ isModerator?, ...otherFields }`

---

### Locations

- **List all locations**
  - `GET /locations`
  - Returns all locations.
- **Get location by ID**
  - `GET /locations/:id`
  - Returns details for a specific location.
- **Create location**
  - `POST /locations`
  - Creates a new location. Requires moderator privileges.
  - Body: `{ name, latitude, longitude, radius }`
- **Update location**
  - `PATCH /locations/:id`
  - Updates a location. Requires moderator privileges.
  - Body: `{ name?, latitude?, longitude?, radius? }`
- **Delete location**
  - `DELETE /locations/:id`
  - Deletes a location. Requires moderator privileges.

---

### Thrift Store Locations Sync
To support real-time thrift store quest creation from the Muscle Mommies integration:

Import thrift stores to database and optionally create quests
POST /locations/import-thrift-to-db

Headers: Requires Authorization: Bearer <your-access-token>

Query params:

* defaultRadius (optional): Default radius in meters for each location (default 50)

* createQuests (optional): Boolean, whether to create quests for imported locations (default true)

* dryRun (optional): Boolean, if true, returns preview without modifying data (default false)

* syncIfStale (optional): Boolean, only sync if last sync is older than TTL (5 mins default, default true)

* Behavior: Fetches thrift stores from the external Muscle Mommies API, filters to those within the Wits Campus radius for safety, deduplicates existing locations, inserts new locations, and optionally generates quests linked to those locations.

* Returns: JSON summary of processed stores, newly created locations, quests created, and timestamp of last sync.

This synchronization endpoint is designed to be triggered on each quests page load to ensure up-to-date thrift store data is always available for users.

---

### Leaderboard

- **Get leaderboard**
  - `GET /leaderboard`
  - Returns leaderboard data, optionally filtered by period, user, or ID.
  - Query params: `periodType` (`year`, `month`, `week`), `start`, `end`, `userId`, `id`

---

### Private Leaderboard

- **Get private leaderboard**
  - `GET /private-leaderboard/:id`
  - Returns a private leaderboard by ID.
- **Create private leaderboard**
  - `POST /private-leaderboard`
  - Creates a new private leaderboard. Requires authentication.
  - Body: `{ name, description?, members }`
- **Update private leaderboard**
  - `PATCH /private-leaderboard/:id`
  - Updates a private leaderboard. Requires moderator privileges.
  - Body: `{ name?, description?, members? }`
- **Delete private leaderboard**
  - `DELETE /private-leaderboard/:id`
  - Deletes a private leaderboard. Requires moderator privileges.

---

### Quiz

- **List all quizzes**
  - `GET /quiz`
  - Returns all quizzes.
- **Get quiz by ID**
  - `GET /quiz/:id`
  - Returns details for a specific quiz.
- **Create quiz**
  - `POST /quiz`
  - Creates a new quiz. Requires authentication.
  - Body: `{ name, questions, createdBy }`
- **Update quiz**
  - `PATCH /quiz/:id`
  - Updates a quiz. Requires moderator privileges.
  - Body: `{ name?, questions? }`
- **Delete quiz**
  - `DELETE /quiz/:id`
  - Deletes a quiz. Requires moderator privileges.

---

## Example Request

```sh
curl -H "Authorization: Bearer <your-access-token>" \
  https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net/collectibles
```

---

## Notes

- All endpoints return JSON.
- Protected endpoints require a valid Supabase JWT.
- Moderator-only endpoints require moderator privileges.
- Some endpoints may require additional fields; see backend code for details.

---

## Contact

For questions or issues, please open an issue on our repository.