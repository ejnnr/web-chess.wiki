# REST API

THIS IS ONLY A DRAFT AND NOT IMPLEMENTED YET. IT WILL PROBABLY CHANGE QUITE A LOT.

This is the full documentation of the RESTful API used by web-chess for communication between server and client.
As of now there is only the Web App as a client, but in the future there might be other ones, for example to facilitate integration with common chess programs.

## General

The REST API is only available in JSON. The entrypoint is /api. If you want to use another one, e.g. a subdomain, use .htaccess to do so.

## List of resources

All resources that are accessible via GET can also be used with HEAD to return headers only. If a method for a resource is not listed below, that means, that it can't be used for that resource and will probably return an error message.

| Resource URL                 | Method   | Description                                                 |
|------------------------------|----------|-------------------------------------------------------------|
| /databases                   | GET      | Returns a list of databases available to the authenticated user |
| /databases                   | POST     | Creates a new database owned by the authenticated user      |
| /databases/{id}              | GET      | Returns a representation of the database {id}               |
| /databases/{id}              | PUT      | Overwrites the database {id}                                |
| /databases/{id}              | PATCH    | Changes specific properties of database {id}                |
| /databases/{id}              | DELETE   | Deletes the database with all its games                     |
| /databases/{id}/games        | GET      | Returns a list of games in database {id}                    |
| /databases/{id}/games        | POST     | Adds a new game to database {id}                            |
| /databases/{id}/games/{id}   | GET      | Returns the complete game {id}                              |
| /databases/{id}/games/{id}   | PUT      | Overwrites the game                                         |
| /databases/{id}/games/{id}   | PATCH    | Changes specific properties of the games                    |
| /databases/{id}/games/{id}   | DELETE   | Deletes the game                                            |
| /users                       | GET      | Returns a list of al users                                  |
| /users                       | POST     | Creates a new user                                          |
| /users/{id}                  | GET      | Returns a representation of the user {id}. If not authenticated as that user, only public information is shown.               |
| /users/{id}                  | PUT      | Overwrites the user {id}                                    |
| /users/{id}                  | PATCH    | Changes specific properties of user {id}                    |
| /users/{id}                  | DELETE   | Deletes the user {id}                                       |
| /user                        | GET      | Returns a representation of the currently authenticated user|
| /user                        | PUT      | Overwrites the currently authenticated user                 |
| /user                        | PATCH    | Changes specific properties of currently authenticated user |
| /user                        | DELETE   | Deletes the currently authenticated user                    |

## Details
### Databases
#### List databases
`GET /databases`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|
| count               | The number of databases to retrieve                                       |
| page                | The page number                                                           |
| sort                | Either 'creationDate', 'modificationDate', 'owner', 'gameCount' or 'name' |
| direction           | Either 'asc' or 'desc'                                                    |

**Example Response:**

    {
      "href": "https://web-chess.com/api/databases?count=2",
      "type": "collection",
      "totalItemCount": 124,
      "nextUrl": "https://web-chess.com/databases?count=2&page=2",
      "lastUrl": "https://web-chess.com/databases?count=2&page=62",
      "items": [
        {
          "href": "https://web-chess.com/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb",
          "name": "My own games",
          "owner": "username123",
          "ownerUrl": "https://web-chess.com/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
          "gameCount": 104
        },
        {
          "href": "https://web-chess.com/api/databases/784f5693-7a2a-4147-baee-fe4345c97e05",
          "name": "Grandmaster game collection 1",
          "owner": "another_user",
          "ownerUrl": "https://web-chess.com/api/users/9f5f69a8-9375-457c-82d7-1c07c15781c1",
          "gameCount": 523
        }
      ]
    }

#### Retitrieve one database

`GET /databases/{id}`

**Parameters**

| Name                | Description                                                               |
|---------------------|---------------------------------------------------------------------------|

**Example Response:**

    {
      "href": "https://web-chess.com/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb",
      "type": "resource",
      "name": "My own games",
      "owner": "username123",
      "ownerUrl": "https://web-chess.com/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
      "gameCount": 104,
      "gamesUrl": "https://web-chess.com/api/databases/6308ecb7-00cc-4b5c-95a3-ff00d9e76fbb/games",
      "creationDate": "2012-08-04T12:26:02Z",
      "modificationDate": "2014-11-27T18:45:56Z",
      "visibility": "shared"
    }