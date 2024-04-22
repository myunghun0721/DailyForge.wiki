# Database Schema and Backend Routes

## Database Schema
![image](https://github.com/myunghun0721/treasure-hunt/assets/46683500/ab3961b4-a075-4b2a-91c0-a5d85bded4c6)

## Backend Routes
### Avatars
`GET /api/avatars`
  * Return the information for all avatars

`POST /api/avatars/new`
  * Creates a new avatar

`GET /api/avatars/:id`
  * Return the information for one avatar

`PUT /api/avatars/:id`
  * Edits the information for one avatar

`DELETE /api/avatars/:id`
  * Deletes an avatar

### Dailies
`GET /api/dailies`
  * Return the information for all dailies

`POST /api/dailies/new`
  * Creates new dailies

`GET /api/dailies/:id`
  * Return the information for one dailies

`PUT /api/dailies/:id`
  * Edits the information for one dailies

`DELETE /api/dailies/:id`
  * Deletes a dailies

### Parties
`GET /api/parties`
  * Return the information for all parties

`POST /api/parties/new`
  * Creates new dailies

`GET /api/parties/:id`
  * Return the information to one party

`PUT /api/parties/:id`
  * Edits the information for one party

`DELETE /api/parties/:id`
  * Deletes a party

### Monsters
`GET /api/monsters`
  * Return the information for all monsters

`POST /api/monsters/new`
  * Creates new monster

`GET /api/monsters/:id`
  * Return the information for one monster

`PUT /api/monsters/:id`
  * Edits the information for one monster

`DELETE /api/parties/:id`
  * Deletes a monster