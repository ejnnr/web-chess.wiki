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
