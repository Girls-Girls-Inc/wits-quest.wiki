# WitsQuest API Documentation

This document describes how to interact with our backend services for collectibles, quests, users, locations, and leaderboards.

**Base URL:**  
`https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net/`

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
  - `GET /collectibles/user/:userId`
  - Requires authentication (moderators can view any user)

### Quests

- **List all quests**
  - `GET /quests`
- **Get a quest by ID**
  - `GET /quests/:id`
- **Create a quest**
  - `POST /quests`
  - Requires authentication
- **Update a quest**
  - `PATCH /quests/:id`
  - Requires moderator privileges
- **Delete a quest**
  - `DELETE /quests/:id`
  - Requires moderator privileges

### Users

- **List all users**
  - `GET /users`
- **Get a user by ID**
  - `GET /users/:id`
- **Update a user**
  - `PATCH /users/:id`
  - Requires authentication

### Locations

- **List all locations**
  - `GET /locations`
- **Get a location by ID**
  - `GET /locations/:id`
- **Create a location**
  - `POST /locations`
  - Requires moderator privileges
- **Update a location**
  - `PATCH /locations/:id`
  - Requires moderator privileges
- **Delete a location**
  - `DELETE /locations/:id`
  - Requires moderator privileges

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

---
