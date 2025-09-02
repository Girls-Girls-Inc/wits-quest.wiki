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

---

## Endpoints

### Collectibles

- **List all collectibles**
  - `GET /collectibles`
  - Query params: `search`, `limit`, `offset`
- **Get a collectible by ID**
  - `GET /collectibles/:id`
- **Create a collectible**
  - `POST /collectibles`
  - Body: `{ name, description?, imageUrl?, createdAt? }`
  - Requires authentication
- **Update a collectible**
  - `PATCH /collectibles/:id`
  - Body: `{ name?, description?, imageUrl? }`
  - Requires moderator privileges
- **Delete a collectible**
  - `DELETE /collectibles/:id`
  - Requires moderator privileges
- **List collectibles for a user**
  - `GET /users/:userId/collectibles`
  - Requires authentication (moderators can view any user)
- **Add a collectible to a user's inventory**
  - `POST /users/:userId/collectibles/:collectibleId`
  - Body: `{ earnedAt? }`
  - Requires authentication (moderators or the user themself)
- **Dropdown/simple list**
  - `GET /collectibles/simple`
  - Query params: `id`, `name`

---

### Quests

- **List all quests**
  - `GET /quests`
  - Query params: `createdBy`
- **Get a quest by ID**
  - `GET /quests/:id`  
  - `id` -> `userId`
- **Create a quest**
  - `POST /quests`
  - Body: `{ name, description, collectibleId, locationId, pointsAchievable, isActive?, createdBy }`
  - Requires authentication
- **Update a quest**
  - `PUT /quests/:id`
  - Body: `{ name?, description?, collectibleId?, locationId?, pointsAchievable?, isActive? }`
  - Requires moderator privileges
- **Delete a quest**
  - `DELETE /quests/:id`
  - Requires moderator privileges

#### User Quests

- **Add a quest to the current user's list**
  - `POST /user-quests`
  - Body: `{ questId }`
  - Requires authentication
- **List current user's quests**
  - `GET /user-quests`
  - Requires authentication
- **Mark a quest as complete**
  - `POST /user-quests/:id/complete`
  - Body: `{ questId }`
  - Requires authentication

---

### Users

- **List all users**
  - `GET /users`
- **Get a user by ID**
  - `GET /users/:id`
  - `id` -> `userId`
- **Update a user**
  - `PATCH /users/:id`
  - Body: `{ isModerator?, ...otherFields }`
  - Requires authentication (moderator for isModerator)
- **Get current user profile**
  - `GET /users/me`
  - Requires authentication

---

### Locations

- **List all locations**
  - `GET /locations`
- **Get a location by ID**
  - `GET /locations/:id`
- **Create a location**
  - `POST /locations`
  - Body: `{ name, latitude, longitude, radius }`
  - Requires moderator privileges
- **Update a location**
  - `PATCH /locations/:id`
  - Body: `{ name?, latitude?, longitude?, radius? }`
  - Requires moderator privileges
- **Delete a location**
  - `DELETE /locations/:id`
  - Requires moderator privileges

---

### Leaderboard

- **Get leaderboard**
  - `GET /leaderboard`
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

For questions or issues, please open an issue on our repository