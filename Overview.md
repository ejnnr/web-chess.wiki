# Overview for developers

OUTDATED!!!

## Introduction

This document is intended to giva a brief overview on how web-chess is structured. If you are a developer, this should be quite interesting for you.
Otherwise the stuff in here is probably not important for you, but of course it could still be interesting if you want to understand web-chess better.

The whole project can be roughly divided into two major parts: the frontend and the backend.
The frontend is the webpage the user actually sees, including all javascript libraries (e.g. jquery), so basically everythin that's executed on the client.

The backend on the other hand is everything running on the server, so all the php code.

## The backend

The backend consists of four major parts:
* the Database API
* the Chess API
* the User Management
* the server-side Ajax implementation

### The Database API

This API provides a uniform interface for accessing databases, regardless of the actual database used. Theoratically even file-based storage systems using
no database at all could be implemented and everything else would still work without changes.

### The Chess API

This is the API used as an interface between the Database API and the requests from the client.
It provides functions to create,change and delete databases and games as well as functions to search for databases or games.

### The User Management

The User Management has two major functions:
* creating and changing user accounts
* providing a method of authentication

The second one means that is it also responsible for telling the Chess API if a user is allowed to perform a certain action.

### AJAX

The AJAX implementation is simply an interface between the frontend and the rest of the backend.

### Example

Let's take a look at what happens if a user saves a new game in the frontend:

1. the frontend sends an AJAX request to a file called ajax/newGame.php or something like that
2. newGame.php does some basic testing to check whether the request is complete and syntactically correct, parses it and then calls a function provided by the Chess API
3. this function first checks asks the User Management if the user currently logged in has the permission to create a game in that database
4. the User Management finds out who's currently logged in via the current Session and then looks up this user's permission using the Database API
5. If the User Managemtn returns true, the Chess API now converts the game (which was sent in PGN) into the format it will be saved in in the database and checks whether it is actually a legal game.
6. Finally it adds this game to the database via the Database API
