# Database Model

# User Model

This page describes all properties of a database in web-chess. It is not specifically about the Eloquent model used in the backend but rather uses the JSON representation as a guideline.

## Summary representation

The summary representation, i.e. a shortened form of the full representation, looks as follows:

## Full representation

```JSON
{
    "href": "https://example.org/api/databases/a1bf7efb-5f6e-4523-ad8b-d2c5805c8370",
    "name": "My own games",
    "owner": "example_user",
    "ownerUrl": "https://example.org/api/users/e039360e-ed8b-4f47-a3d3-1f0e88ade4cd",
    "creationDate": "2012-02-25T18:58:02Z",
    "updateDate": "2013-11-21T08:17:29Z",
    "tags": [
        "annotated"
    ],
    "gameCount": 92,
    "gamesUrl": "https://example.org/api/databases/a1bf7efb-5f6e-4523-ad8b-d2c5805c8370/games",
    "shared": true,
    "sharesUrl": "https://example.org/api/databases/a1bf7efb-5f6e-4523-ad8b-d2c5805c8370/shares",
    "publicAccess": 0
}
```

| Name       | Validation                | Description                                                 |
|------------|---------------------------|-------------------------------------------------------------|
| name       | almost anything, NOT unique | The name of the database as displayed to users            |
| owner      | see [[User Model]]        | The user name of the owner                                  |
| tags       | each tag must be alphanumeric with dashes and underscores | An array of tags associated with the database |
| gameCount  | integer, read-only        | The total number of games THAT THE AUTHENTICATED USER IS AUTHORIZED TO SEE |
| shared     | boolean, read-only        | Whether the database is shared with at least one user. To modify use /databases/{id}/shares |
| publicAccess | see [[Authorization]]   | The amount of access that someone who is not logged in will have |