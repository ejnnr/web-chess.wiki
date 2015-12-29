# REST API

This is the preview for the webchess REST API v0.1

## General

The REST API is only available in JSON. The entrypoint is /api. If you want to use another one, e.g. a subdomain, use .htaccess to do so.

## Authentication

The API uses HTTP Basic Authentication. Therefore it should NEVER be used without TLS encryption! The password will be sent in clear text on each request otherwise.

## Response Codes

The API will return the following response codes:
- 200 in most cases after GET, HEAD, PUT and PATCH
- 201 after successful POST
- 204 after successful DELETE
- 401 if the client is not authorized to perform the requested action and is not authenticated
- 401 id the client is accessing a resource that can only be accessed by authenticated clients unauthenticated (e.g. /user)
- 403 if the client is not authorized to perform the requested action but is authenticated
- 404 if the client is accessing a non-existing endpoint or a non-existing resource
- 405 if the client is using a disallowed method on a resource (e.g. POST on /users/{id})
- 422 if the client is trying to create a resource with invalid input (response will contain validaation information in JSON format)
- 500

TODO: implement 418

## List of resources

All resources that are accessible via GET can also be used with HEAD to return headers only. If a method for a resource is not listed below, that means, that it can't be used for that resource and will return 405.

| Resource URL                 | Method   | Description                                                 |
|------------------------------|----------|-------------------------------------------------------------|
| /                            | GET      | Returns list of all available endpoints                     |
| /tags                        | GET      | Returns a list of tags available                            |
| /tags                        | POST     | Creates a new tag owned by the authenticated user           |
| /tags/{id}                   | GET      | Returns a representation of the tag {id}                    |
| /tags/{id}                   | PATCH    | Changes specific properties of tag {id}                     |
| /tags/{id}                   | DELETE   | Deletes the tag                                             |
| /games                       | GET      | Returns a list of games available to the current user       |
| /games/{id}                  | GET      | Returns the complete game {id}                              |
| /games/{id}                  | PATCH    | Changes specific properties of the games                    |
| /games/{id}                  | DELETE   | Deletes the game                                            |
| /games/{id}/tags             | GET      | Returns a list of all tags belonging to the game            |
| /games/{id}/tags             | POST     | Add a new tag to the game (body should only contain {data: <id of tag> } |
| /games/{id}/tags/{id}        | DELETE   | Removes the tag from the game                               |             
| /users                       | GET      | Returns a list of all users                                 |
| /users                       | POST     | Creates a new user                                          |
| /users/{id}                  | GET      | Returns a representation of the user {id}. If not authenticated as that user, only public information is shown.               |
| /users/{id}                  | PATCH    | Changes specific properties of user {id}                    |
| /users/{id}                  | DELETE   | Deletes the user {id}                                       |
| /user                        | GET      | Returns a representation of the currently authenticated user|
| /user                        | PATCH    | Changes specific properties of currently authenticated user |
| /user                        | DELETE   | Deletes the currently authenticated user TODO:implement     |

## Parameters on GET requests

The following parameters are available on all GET requests:
- `select=<string>;<string>` The properties to retrieve

The following parameters are available for all GET requests of resource collections:
- `page=<int>`
- `search=<string>`
- `searchFields=<string>;<string>`
- `orderBy=<string>` The field the resources will be ordered by
- `direction=<asc|desc>`
- `include=<string>;<string>` relationships to include

The folloing parameter is only available for GET /games:
- `tag=<int>;<int>` tag ids the game must have