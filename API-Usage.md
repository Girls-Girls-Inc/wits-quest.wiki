# WitsQuest API Documentation

This document describes how to interact with our backend services for collectibles, quests, users, locations, and leaderboards.

**Base URL:**  
`https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net`

---

## Authentication

Most endpoints require a Bearer token (Supabase JWT) in the `Authorization` header:

```
Authorization: Bearer <your-access-token>
```

### How to copy your Bearer token

- From the app: Log in, then open browser DevTools → Application → Local Storage → find the supabase.auth.token entry. Expand it and copy the access_token field.
- Paste that token into your API client (e.g., Postman, curl) in the Authorization header.

---

## Endpoints

### Collectibles

- **List all collectibles**
  - `GET /collectibles`
  - _Returns a paginated list of all collectibles. Supports search and pagination._
  - Query params: `search`, `limit`, `offset`
- **Get a collectible by ID**
  - `GET /collectibles/:id`
  - _Returns details for a specific collectible by its ID._
- **Create a collectible**
  - `POST /collectibles`
  - _Creates a new collectible. Requires authentication._
  - Body: `{ name, description?, imageUrl?, createdAt? }`
- **Update a collectible**
  - `PATCH /collectibles/:id`
  - _Updates fields of an existing collectible. Requires moderator privileges._
  - Body: `{ name?, description?, imageUrl? }`
- **Delete a collectible**
  - `DELETE /collectibles/:id`
  - _Deletes a collectible. Requires moderator privileges._
- **List collectibles for a user**
  - `GET /users/:userId/collectibles`
  - _Lists all collectibles owned by a specific user. Moderators can view any user._
- **Add a collectible to a user's inventory**
  - `POST /users/:userId/collectibles/:collectibleId`
  - _Adds a collectible to a user's inventory (idempotent). Requires authentication (moderator or self)._
  - Body: `{ earnedAt? }`
- **Dropdown/simple list**
  - `GET /collectibles/simple`
  - _Returns a simple list of collectibles for dropdowns or quick lookups._
  - Query params: `id`, `name`

---

### Quests

- **List all quests**
  - `GET /quests`
  - _Returns a list of all quests. Can filter by creator._
  - Query params: `createdBy`
- **Get a quest by ID**
  - `GET /quests/:id`
  - _Returns details for a specific quest by the user who created it ID._
- **Create a quest**
  - `POST /quests`
  - _Creates a new quest. Requires authentication._
  - Body: `{ name, description, collectibleId, locationId, pointsAchievable, isActive?, createdBy }`
- **Update a quest**
  - `PUT /quests/:id`
  - _Updates an existing quest. Requires moderator privileges._
  - Body: `{ name?, description?, collectibleId?, locationId?, pointsAchievable?, isActive? }`
- **Delete a quest**
  - `DELETE /quests/:id`
  - _Deletes a quest. Requires moderator privileges._

#### User Quests

- **Add a quest to the current user's list**
  - `POST /user-quests`
  - _Adds a quest to the current user's active quests. Requires authentication._
  - Body: `{ questId }`
- **List current user's quests**
  - `GET /user-quests`
  - _Lists all quests the current user is participating in._
- **Mark a quest as complete**
  - `POST /user-quests/:id/complete`
  - _Marks a user quest as complete and awards points. Requires authentication._
  - Body: `{ questId }`

---

### Users

- **List all users**
  - `GET /users`
  - _Returns a list of all users._
- **Get a user by ID**
  - `GET /users/:id`
  - _Returns details for a specific user by their ID._
- **Update a user**
  - `PATCH /users/:id`
  - _Updates user fields (e.g., moderator status). Requires authentication (moderator for isModerator)._
  - Body: `{ isModerator?, ...otherFields }`

---

### Locations

- **List all locations**
  - `GET /locations`
  - _Returns a list of all locations._
- **Get a location by ID**
  - `GET /locations/:id`
  - _Returns details for a specific location by its ID._
- **Create a location**
  - `POST /locations`
  - _Creates a new location. Requires moderator privileges._
  - Body: `{ name, latitude, longitude, radius }`
- **Update a location**
  - `PATCH /locations/:id`
  - _Updates an existing location. Requires moderator privileges._
  - Body: `{ name?, latitude?, longitude?, radius? }`
- **Delete a location**
  - `DELETE /locations/:id`
  - _Deletes a location. Requires moderator privileges._

---

### Leaderboard

- **Get leaderboard**
  - `GET /leaderboard`
  - _Returns leaderboard data, optionally filtered by period, user, or ID._
  - Query params: `periodType` (`year`, `month`, `week`), `start`, `end`, `userId`, `id`

---

## Example Request

```sh
curl -H "Authorization: Bearer <your-access-token>" \
  https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net/collectibles
```

---

## Notes

- All endpoints return JSON.
- For protected endpoints, you must provide a valid Supabase JWT.
- Moderator-only endpoints require the user to have moderator privileges.
- Some endpoints may require additional fields; see the backend code for details.

---

## Contact

For questions or issues, please open an issue on our repository.