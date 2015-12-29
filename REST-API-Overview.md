# REST API

THIS IS ONLY A DRAFT AND NOT IMPLEMENTED YET. IT WILL PROBABLY CHANGE QUITE A LOT.

FOR MOST UP-TO-DATE VERSION HAVE A LOOK INSIDE THE 'MODELS AND FORMATS' CATEGORY.

This is the full documentation of the RESTful API used by web-chess for communication between server and client.
As of now there is only the Web App as a client, but in the future there might be other ones, for example to facilitate integration with common chess programs.

## General

The REST API is only available in JSON. The entrypoint is /api. If you want to use another one, e.g. a subdomain, use .htaccess to do so.

## Authentication

The API uses HTTP Basic Authentication. Therefore it should NEVER be used without TLS encryption! The password will be sent in clear text on each request otherwise.

## List of resources

All resources that are accessible via GET can also be used with HEAD to return headers only. If a method for a resource is not listed below, that means, that it can't be used for that resource and will probably return an error message.

| Resource URL                 | Method   | Description                                                 |
|------------------------------|----------|-------------------------------------------------------------|
| /                            | GET      | Returns list of all available endpoints                     |
| /databases                   | GET      | Returns a list of databases available to the authenticated user |
| /databases                   | POST     | Creates a new database owned by the authenticated user      |
| /databases/{id}              | GET      | Returns a representation of the database {id}               |
| /databases/{id}              | PUT      | Overwrites the database {id}                                |
| /databases/{id}              | PATCH    | Changes specific properties of database {id}                |
| /databases/{id}              | DELETE   | Deletes the database with all its games                     |
| /databases/{id}/games        | GET      | Returns a list of games in database {id}                    |
| /databases/{id}/games        | POST     | Adds a new game to database {id}                            |
| /games                       | GET      | Returns a list of games available to the current user       |
| /games/{id}                  | GET      | Returns the complete game {id}                              |
| /games/{id}                  | PUT      | Overwrites the game                                         |
| /games/{id}                  | PATCH    | Changes specific properties of the games                    |
| /games/{id}                  | DELETE   | Deletes the game                                            |
| /users                       | GET      | Returns a list of al users                                  |
| /users                       | POST     | Creates a new user                                          |
| /users/{id}                  | GET      | Returns a representation of the user {id}. If not authenticated as that user, only public information is shown.               |
| /users/{id}                  | PUT      | Overwrites the user {id}                                    |
| /users/{id}                  | PATCH    | Changes specific properties of user {id}                    |
| /users/{id}                  | DELETE   | Deletes the user {id}                                       |
| /users/{id}/databases        | GET      | Returns a list of databases belonging to the user {id}      |
| _/users/{id}/databases_      | _POST_   | _DOESN'T EXIST. Use /databases instead_                     |
| /user                        | GET      | Returns a representation of the currently authenticated user|
| /user                        | PUT      | Overwrites the currently authenticated user                 |
| /user                        | PATCH    | Changes specific properties of currently authenticated user |
| /user                        | DELETE   | Deletes the currently authenticated user                    |
| /user/databases              | GET      | Returns a list of databases belonging to the authenticated user|
| _/user/databases_            | _POST_   | _DOESN'T EXIST. Use /databases instead_                     |

## Details
### Databases
#### List databases
`GET /databases`
`GET /users/{id}/databases`
`GET /user/databases`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|
| count               | The number of databases to retrieve                                       |
| page                | The page number                                                           |
| sort                | Either 'creationDate', 'modificationDate', 'owner', 'gameCount' or 'name' |
| direction           | Either 'asc' or 'desc'                                                    |

**Example Response:**
```JSON
{
    "href": "https://example.org/api/databases?count=2",
    "type": "collection",
    "totalItemCount": 124,
    "nextUrl": "https://example.org/databases?count=2&page=2",
    "lastUrl": "https://example.org/databases?count=2&page=62",
    "items": [
        {
            "href": "https://example.org/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb",
            "name": "My own games",
            "owner": "username123",
            "ownerUrl": "https://example.org/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
            "gameCount": 104
        },
        {
            "href": "https://example.org/api/databases/784f5693-7a2a-4147-baee-fe4345c97e05",
            "name": "Grandmaster game collection 1",
            "owner": "another_user",
            "ownerUrl": "https://example.org/api/users/9f5f69a8-9375-457c-82d7-1c07c15781c1",
            "gameCount": 523
        }
    ]
}
```
#### Retrieve one database

`GET /databases/{id}`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|

**Example Response:**

```JSON
{
    "href": "https://example.org/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb",
    "type": "resource",
    "name": "My own games",
    "owner": "username123",
    "ownerUrl": "https://example.org/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
    "gameCount": 104,
    "gamesUrl": "https://example.org/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb/games",
    "creationDate": "2012-08-04T12:26:02Z",
    "modificationDate": "2014-11-27T18:45:56Z",
    "visibility": "shared"
}
```

#### Create a new database

`POST /databases`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|

**Example Request:**

```JSON
{
    "name": "My own games",
    "publicAccessLevel": 0
}
```

The Response contains a complete JSON representation of the newly created database - the same you would get if you issued `GET /databases/{id}`.

#### Get a list of games
`GET /databases/{id}/games`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|
| count               | The number of games to retrieve                                           |
| page                | The page number                                                           |
| sort                | Either 'creationDate' or 'modificationDate'                               |
| direction           | Either 'asc' or 'desc'                                                    |


**Example Response:**

```JSON
{
    "href": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games",
    "type": "collection",
    "totalItemCount": 34,
    "nextUrl": "https://example.org/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games?count=2&page=2",
    "lastUrl": "https://example.org/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games?count=2&page=17",
    "items": [
        {
            "href": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games/2ff10beb-ab3e-413e-be8c-420082606ee2",
        },
        {
            "href": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games/2e989594-0a38-4862-851c-01dd89e1e662",
        }
    ],
    "databaseUrl": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461"
}
```        

#### Get a game
`GET /databases/{id}/games/{id}`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|

**Example Response:**
```JSON
{
    "href": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461/games/fb761905-3f15-453f-842b-cc64f1a72b68",
    "type": "resource",
    "creationDate": "2013-03-29T20:34:24Z",
    "modificationDate": "2013-03-29T20:34:24Z",
    "databaseUrl": "https://example.org/api/databases/94679a79-3bed-45b3-95d7-13902e4c5461",
    "JCF": {
        "gameInfo": {
            "eventInfo": {
                "event": "Some tournament",
                "site": "Alpha Centauri",
                "date": "2328-06-23"
            },
            "whiteInfo": {
                "name": "John Doe",
                "elo": 4126
            },
            "blackInfo": {
                "name": "Alien X-3552",
                "elo": 104
            },
            "termination": "time",
            "result": 1
        },
        "moves": [
            {
                "from": "b1",
                "to": "a3",
                "comment": "What an excellent move! The knight is very well placed on a3 and seriously pressurizes the black kingside.",
                "NAG": [
                    3
                ]
            },
            {
                "from": "e7",
                "to": "e5",
                "comment": "Black is helpless against his oppnonents attack. This move only makes things worse because it weakens the black king.",
                "NAG": [
                    2
                ],
                "variations": [
                    [
                        {
                            "from": "g8",
                            "to": "h6",
                            "comment": "This would have been the correct answer, protecting the vulnerable f7 square"
                        },
                        {
                            "from": "a3",
                            "to": "c4",
                            "comment": "But after this move, black can basically resign"
                        }
                    ]
                ]
            },
            {
                "from": "g1",
                "to": "h3",
                "comment": "Bringing the other knight into the attack. Black seemed to be so irritated by his oppnonents moves, that he lost on time."
            }
        ]
    }
}
```

(For more information about the format the actual game is transferred in see [[JCF]])

### Users
#### Get a list of users
`GET /users`

**Paramters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|
| count               | The number of users to retrieve                                           |
| page                | The page number                                                           |
| sort                | Either 'name', 'creationDate' or 'lastActive'                             |
| direction           | Either 'asc' or 'desc'                                                    |

**Example Response:**

```JSON
{
    "href": "http://example.org/api/users",
    "type": "collection",
    "totalItemCount": 56,
    "nextUrl": "http://example.org/api/users?count=2&page=2",
    "lastUrl": "http://example.org/api/users&count=2&page=28",
    "items": [
        {
            "href": "https://example.org/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
            "name": "username123"
        },
        {
            "href": "http://example.org/api/users/a228d7e7-0c8b-4c45-a3f7-c42bc225bd99",
            "name": "user2"
        }
    ]
}
```

#### Get a single user
`GET /user`
`GET /users/{id}`

**Paramters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|

**Example Response:**

```JSON
{
    "href": "http://example.org/api/user",
    "type": "resource",
    "name": "username123",
    "fullName": "John Doe",
    "lastActive": "2015-09-23T09:28:19Z",
    "creationDate": "2012-02-25T18:58:02Z",
    "roles": [
        "admin",
        "user"
    ],
    "ratings": [
        {
            "name": "ELO",
            "value": 2351
        }
    ],
    "contact": {
        "email": "email@example.org"
    },
    "title": "FM"
}
```