# Backend Routes
Due to the simplified nature of the backend, routes have very minimal verification requirements.

## `/api`
Route branch for all Database API calls.

### `GET /api/csrf/restore`
**Development Route Only.** Returns a new CSRF token to use for other API calls that require authentication.

### `/api/custom-equippables`
Pertains to routes dealing with (secondary feature) Custom Equippables. As a reminder, these count as enhanced Primary Weapons or Devices that have different stats than their usual counterparts.

#### `GET /api/custom-equippables/:customEquippableId`
Returns the full data of a single Custom Equippable based on the URL parameter.

#### `POST /api/custom-equippables`
Creates a new Custom Equipable given a base equipment's type and ID, as well as stats modified by the user. Requires session authentication.

The body requires the following:
* `equippableType`: The type of equipment to specify. Validates if the type is `Primary` or `Devices`.
* `equippableId`: The ID of the equippable. This is verified in the Redux state, not here.
* `stats`: The modified stats to substitute for the main stats. Stringified JSON data, cannot be verified here.

### `/api/loadouts`
Pertains to routes dealing with (primary feature) Loadouts. Loadouts are highly complex and the majority of its data is stringified JSON verified by React/Redux, not here.

#### `GET /api/loadouts`
Returns the data of up to 10 Loadouts, as well as the data of their owners.
* Note: Modifiable query parameters were not implemented due to time constraints.

#### `GET /api/loadouts/:loadoutId`
Returns the full data of a single Loadout based on the URL parameter.

#### `POST /api/loadouts`
Creates a new Loadout given the data stored in the Loadout Builder's Redux state. Requires session authentication.

The body requires the following:
* `name`: The Loadout's name.
* `shipId`: The ID of the ship used for the Loadout.
* `enhancements`: Stringified JSON data of the Loadout's Enhancements.
* `primaryWeapons`: Stringified JSON data of the Loadout's Primary Weapons.
* `secondaryWeapons`: Stringified JSON data of the Loadout's Secondary Weapons.
* `devices`: Stringified JSON data of the Loadout's Devices.
* `consumables`: Stringified JSON data of the Loadout's Consumables.

#### `PUT /api/loadouts/:loadoutId`
Modifies the Loadout specified in the URL parameter with new data passed in from the Builder. Requires session authentication.

The body requires the following:
* `name`: The Loadout's name.
* `shipId`: The ID of the ship used for the Loadout.
* `enhancements`: Stringified JSON data of the Loadout's Enhancements.
* `primaryWeapons`: Stringified JSON data of the Loadout's Primary Weapons.
* `secondaryWeapons`: Stringified JSON data of the Loadout's Secondary Weapons.
* `devices`: Stringified JSON data of the Loadout's Devices.
* `consumables`: Stringified JSON data of the Loadout's Consumables.

#### `DELETE /api/loadouts/:loadoutId`
Deletes the Loadout specified in the URL parameter. Requires session authentication.

### `/api/session` & `/api/users`
Pertains to routes dealing with the site's user & user authentication system.

#### `GET /api/session`
Returns the current session user, if one exists. Returns null otherwise.

#### `POST /api/session`
Performs a user login given provided credential & password. **Performs all Auth-Me validation steps. **

The body requires the following:
* `credential`: The user's username or email.
* `password`: The user's password.

#### `DELETE /api/session`
Performs a user logout by clearing the session token.

#### `POST /api/users`
Performs a user signup given provided information. **Performs all Auth-Me validation steps.**

The body requires the following:
* `email`: The email to assign to the account.
* `username`: The username to assign to the account. Must be unique.
* `password`: The password to assign to the account. Hashed by `bcryptjs` before being sent to the database.
* `firstName`: The user's first name.
* `lastName`: The user's last name.

## `/img-assets`
Route branch for all AWS S3 bucket calls.

### `GET /img-assets/*`
Returns a signed URL from AWS that directly links to an image in the S3 bucket. Uses access keys stored in `.env`.

## `GET /favicon.ico`
This catches the _browser request_ to get a favicon when directly accessing a backend route. Because the backend is not intended to ever be accessed by a browser, it has no favicon; so, rather than returning an error, the backend will simply intercept this request and return Status Code `204 No Content`.

## `GET /`, `GET /!api`
**Production Route Only.** Serves `index/html` from the built React app.