# Authorization

## Roles

There are different roles a user can have:
* `user`: As of now every user has this role. In the future there might be some special users not having it.
* `admin`: This role grants access to basically everything. It means the user can view and edit other poeples databases and games and delete users. If registering is disabled, admins are the ones who will create new users.
* `superadmin`: Not in v0.1. Users with this role will have access to tools like updating the web-chess installation or configuring it.

## Sharing

A user can share their databases or individual games with other users.
There are different methods to share things:
* Sharing directly with one or more users. This means that only people logged in as one of these users have access to the database/game.
* Sharing by link. This generates a link that can then be passed on to other people. Additionally there is optional password protection.
* Making it public. This means everyone has access. You don't even have to be logged in.

When sharing something, a user can also decide how much access other people will have:
* Read (no writing access)
* Comment (can read and write comments but can't change the actual database/game. Note that commend doesn't mean annotating a game but rather writing comments like in a blog)
* Write

Additionally it can also be specified whether a user who has access to the database/game can share it with other people. If they can, they obviously cannot grant other users more rights than they have themselves.

If a database is shared, this means that the user has access to the porperties of the database (name, ...), the list of games (can add/delete games if writing rights are granted) and the game sin the database.