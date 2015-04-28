# User Model

This page describes all properties of a user in web-chess. It is not specifically about the Eloquent model used in the backend but rather uses the JSON representation as a guideline.

## Summary representation

The summary representation, i.e. a shortened form of the full representation, looks as follows:

## Full representation

```JSON
{
    "href": "https://example.org/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
    "databasesUrl": "https://example.org/api/users/2afcfff2-6fcd-4715-9c2b-a1861aa8a419/databases",
    "avatarUrl": "https://example.org/avatar/2afcfff2-6fcd-4715-9c2b-a1861aa8a419",
    "name": "username123",
    "email": "email@example.org",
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

You might want to have a closer look at [[dates]], [[ratings]], [[contact]] and [[titles]] for more information on the corresponding fields.

| Name       | Validation                | Description                                                 |
|------------|---------------------------|-------------------------------------------------------------|
| name       | alphanumeric, dashes and underscores; max: 255 | The login name of the user             |
| email      | existing email address    | The users main email address                                |
| fullName   | letters, whitespaces, dots| The full name of the user (optional)                        |
| lastActive | datetime                  | The time of the users latest activity                       |
| roles      | see [[Authorization]]     | The roles of the user                                       |
| ratings    | see [[ratings]]           | The chess ratings of the user (optional)                    |
| contact    | see [[contact]]           | The contact information of the user (optional)              |
| title      | see [[titles]]            | The chess title (GM, IM, ...) of the user (optional)        |

#### The two email addresses
Just to aviod confusion: The main email address is the one specified on registration where all notifications, ... get sent to. It has to be an **existing** email address and is not optional.

The email in `contact` is the email shown to other users (if set). It is not checked for existence. It is not used for any notifications, password resets, ... This one is optional.