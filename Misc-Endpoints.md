### `GET /v1/scoreboard`

Get all user score changes with timestamps  
Authenticated

#### Input

```
No input required
```

#### Output

```json
{
	"success": true,
	"scores": [
		{
                        "_id": "TRANSACTION_ID",
			"author": "USERNAME_OF_USER",
			"timestamp": "TIMESTAMP",
			"points": "int (positive or negative)"
		},
		{
                        "_id": "TRANSACTION_ID",
			"author": "USERNAME_OF_USER",
			"timestamp": "TIMESTAMP",
			"points": "int (positive or negative)"
		}
	]
}
```

#### Remarks

* The events are **not sorted by user** and this must be done on the client side
* This endpoint is probably very slow (needs to look through every document)
* `points` is non-zero

### `GET /v1/scoreboard/:username`

Returns the score history of a requested user  
Authenticated

#### Input

```
GET: /v1/scoreboard/USERNAME_OF_USER_TO_CHECK
```

#### Output

```json
{
	"success": true,
	"scores": [
		{
			"challenge": "CHALLENGE_NAME",
			"type": "submission/hint",
			"timestamp": "TIMESTAMP",
			"points": "int"
		},
		{
			"challenge": "CHALLENGE_NAME",
			"type": "submission/hint",
			"timestamp": "TIMESTAMP",
			"points": "int"
		}
	],
        "hidden": false // whether the user is hidden due to the "disable admin scores" setting. "scores" will be an empty array
}
```

#### Errors

```
No special errors
```

### `GET /v1/userPoints/:username`

Returns the score of a requested user  
Authenticated

#### Input

```
GET: /v1/userPoints/USERNAME_OF_USER_TO_CHECK
```

#### Output

```json
{
	"success": true,
	"score": 10
        "hidden": false // whether the user is hidden due to the "disable admin scores" setting. "scores" will be an empty array
}
```

#### Errors

```
No special errors
```

### `GET /v1/submissions`

Returns all recorded submissions(transactions)  
Authenticated // Permissions: 2

#### Input

```
No input required
```

#### Output

```json
{
	"success": true,
	"submissions": [
		{
			"_id": "TRANSACTION_ID (like 5ed326c62d0f6f32a834f049)",
			"author": "SUBMITTOR",
			"challenge": "CHALLENGE_NAME",
                        "challengeID": "CHALLENGE_ID",
			"timestamp": "TIMESTAMP",
			"type": "submission/blocked_submission/hint",
			"points": "int",
			"correct": "bool",
			"submission": "SUBMITTED_FLAG",
                        "hint_id": 0, // (optional, only present if it's a hint)
                        "lastChallengeID": 132
		}
	]
}
```

#### Errors

| Error         | Definition                                                   |
| ------------- | ------------------------------------------------------------ |
| `permissions` | The logged-in user does not have sufficient permissions to view submissions |

#### Remarks
* The transaction ID is used to delete submissions

### `POST /adminSettings/`

Change settings in the admin panel (more specifically settings stored in the `cache` collection)  
Authenticated // Permissions: 2

#### Input

```
No input required
```

#### Output

```json
{
	"success": true,
	"setting": "name_of_setting",
    "disable": "setting_value" // This can be a string/integer/boolean
}
```

#### Errors

| Error             | Definition                                                   |
| ----------------- | ------------------------------------------------------------ |
| `permissions`     | The logged-in user does not have sufficient permissions to change settings |
| `invalid-setting` | The setting specified is not a valid setting to be changed   |

#### Remarks

* Please get the initial state of settings from `GET /account/disableStates` and `GET /challenges/disableStates`
* List of valid settings: `["registerDisable", "adminShowDisable", "submissionDisabled", "uploadSize", "uploadPath", "maxSockets"]`

### `POST /profile/upload`

Change the user's profile picture to the file specified
Authenticated 

#### Input

```
A multi-part form data with the file data named "profile_pic"
```

#### Output

```json
{
	"success": true
}
```

#### Errors

| Error         | Definition                                                   |
| ------------- | ------------------------------------------------------------ |
| `no-file`     | No file was uploaded/no file data was uploaded with the name "profile_pic" |
| `only-1-file` | More than 1 file was uploaded                                |
| `too-large`   | The specified file was larger than the file size specified in `cache.uploadSize` (in bytes) |
| `invalid-ext` | The file was not an image file of one of the allowed extensions (`.png`, `.jpg`, `.jpeg`, `.webp`) |
| `file-upload` | There was an issue saving the file. Please check that the uploadPath `cache.uploadPath` has sufficient permissions for the script to save the file there |

#### Remarks

* By default, all images are converted to `.webp` and compressed to save space and load faster
* The library used to convert the image to webp, `sharp` seems to have issues working on Windows, please use a Linux machine if possible.

### `POST /v1/submissions/new`

Authenticated // Permissions: 2

#### Input
```json
{
	"author": "SUBMITTOR",
	"challenge": "CHALLENGE_NAME",
        "challengeID": "CHALLENGE_ID",
	"type": "submission/blocked_submission/hint",
	"points": "int",
	"correct": "bool",
	"submission": "SUBMITTED_FLAG",
        "hint_id": 0, // (optional, only present if it's a hint)
}
```

#### Output
```json
{
	"success": true,
}
```

#### Errors
| Error         | Definition                                                   |
| ------------- | ------------------------------------------------------------ |
| `permissions` | The logged-in user does not have sufficient permissions to create submissions |

#### Remarks
* When adding a new transaction, the scoreboard is updated automatically (live)

### `POST /v1/submissions/edit`

Authenticated // Permissions: 2

#### Input
```json
{
        "id": "TRANSACTION_ID",
	"author": "SUBMITTOR",
	"challenge": "CHALLENGE_NAME",
        "challengeID": "CHALLENGE_ID",
	"type": "submission/blocked_submission/hint",
	"points": "int",
	"correct": "bool",
	"submission": "SUBMITTED_FLAG",
        "hint_id": 0, // (optional, only present if it's a hint)
}
```

#### Output
```json
{
	"success": true,
}
```

#### Errors
| Error         | Definition                                                   |
| ------------- | ------------------------------------------------------------ |
| `permissions` | The logged-in user does not have sufficient permissions to create submissions |

#### Remarks
* When editing a transaction, the scoreboard is updated automatically (live)

### `POST /v1/submissions/delete`

Authenticated // Permissions: 2

#### Input
```json
{
	"ids:" ["CHALLENGE_ID1", ""...]
}
```

#### Output
```json
{
	"success": true,
}
```

#### Errors
| Error         | Definition                                                   |
| ------------- | ------------------------------------------------------------ |
| `not-found` | A list of transaction ids which were not found. Perhaps cause they were already deleted, please refresh the transaction list. Also contains an additional `ids` property containing said ids. |

#### Remarks
* When deleting a transaction, the scoreboard is **not** updated automatically. Please ask the users to refresh the page to update the cache.

### `WEBSOCKET /`

The websocket is currently only used for live scoreboard updates. Please use `wss` if you have `HTTPS` enabled, and `ws` to connect if you don't.

All messages to/from the server are **JSON-encoded** in the following form:

```json
{
	type: "string",
    data: "any JSON/String etc."
}
```

The communication protocol is likely to change if more websocket features are required

#### Live Scoreboard

- First send an `init` packet 

  ```json
  {type: "init", data: {auth: "USER-TOKEN-FOR-AUTHENTICATION", lastChallengeID: 0 }}
  //lastChallengeID is the ID used for tracking whether the cached challenges are up-to-date
  ```

  - Responses (all with type `init` still)
    - `bad-auth`: User token is wrong
    - `missing-auth`: No `auth` property in `data` was found
    - `max-connections`: The account has more than the allowed connections set in `maxSockets` setting
    - If it is none of the above, then the endpoint sends scoreboard data to update the cached scoreboard

- If the client fails to auth with the socket endpoint within 5 seconds, the client is disconnected forcefully
- If the account hits the `max-connections` error, the server will disconnect clients from that account till the allowed limit.
- Once the initialisation is completed, the client will receive any socket broadcasts from the server
- A `score` packet is sent whenever a new hint is bought/challenge is solved to update the live scoreboard:

  ```json
  { type: "score", data: solveDetails }
  ```
