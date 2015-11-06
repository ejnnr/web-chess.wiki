# JSON Chess Format

This is the draft for the format that will be used for tranferring games between the REST API and the frontend.

## Goals
* A parser should not need any very specfic knowledge about the rules of chess, like a legal move generator, to parse games in JCF
* Any game saved in PGN should be convertable to JCF without loss of information
* JCF should be very well suited for annotated games
* Focus should be on readability and convenience, not on disk spcae consumption. Therefore this format isn't suited for storing large amounts of games.

## Example game

    {
        "meta": {
            "event": "Some tournament",
            "site": "Alpha Centauri",
            "date": "2328-06-23",
            "white": {
                "name": "John Doe",
                "ratings": [
                    {
                        "name": "ELO",
                        "value": 4126
                    }
                ]
            },
            "black": {
                "name": "Alien X-3552",
                "ratings": [
                    {
                        "name": "Gnarbalog",
                        "value": 104
                    }
                ]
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
                ],
                "children": [
                    {
                        "from": "e7",
                        "to": "e5",
                        "comment": "Black is helpless against his oppnonents attack. This move only makes things worse because it weakens the black king.",
                        "NAG": [
                            2
                        ],
                        "children": [
                            {
                                "from": "g1",
                                "to": "h3",
                                "comment": "Bringing the other knight into the attack. Black seemed to be so irritated by his oppnonents moves, that he lost on time."
                            }
                        ]
                    },
                    {
                        "from": "g8",
                        "to": "h6",
                        "comment": "This would have been the correct answer, protecting the vulnerable f7 square",
                        "children": [
                            {
                                "from": "a3",
                                "to": "c4",
                                "comment": "But after this move, black can basically resign"
                            }
                        ]
                    }        
                ]
            }
        ]
    }

## General
* Whitespaces (except for those in strings of course) aren't important. If you intend the file to be read by humans, you should probably use line breaks and indentation, but otherwise you don't need them.
* Remember that JSON requires double quotes for strings!
* If any optional property of an object doesn't have a value, it is omitted (instead of beeing set to null).

### Representation of dates, colors, ...
* Use ISO 8601 for dates and times
* Colors are strings of the hexadecimal value of the color (as RGB), e.g. "ffffff" for white. Use lowercase letters.


## Possible headers

* event
* site
* eventDate (ISO 8601)
* date (ISO 8601)
* type: OTB, online, ... (TODO: specify exact names of differnt types)
* boardNumber
* timeControl (TODO: specify format)
* startingPosition: as a FEN (TODO: support other formats?)
* white
 * name
 * ratings: array:
    [
        {
            "name": "ELO",
            "value": 2432
        },
        {
            "name": "DWZ",
            "value": 2398
        }
    ]
 * country TODO: use ISO 3166-1?
 * team
 * title: 'WM', 'GM', 'IM', 'FM', 'NM'
 * type: (engine, human) TODO: specify exact values
* black (see white)
 * name
 * rating
 * team
 * title
 * type
* annotator (see white)
 * name
 * rating
 * contact
  * email
 * country
* opening
* ECO
* termination TODO: specify possible values
* result: 1 (white win), 0.5 (draw), 0 (black win) or -1 (no result)

## Commands

'Commands' in JCF aren't really commands but rather additional properties of a move that will usually be omitted and can often take parameters. Only things that can safely be ignored without missing too much information should be commands. Anything important (like promotion) is therefore a property of the move object. Parsers may ignore commands, but of course some information will be lost in doing so.

Every move object can have a 'commands' array containing a list of command objects. A command object looks as follows:
    
    {
        "command": "command name",
        "parameters": {
            "parameter1Name": "value1",
            "parameter2Name": 25,
            "parameter3Name": [
                "value",
                "other value"
            ]
        }
    }

However most commands don't take that many arguments or even none at all.

### List of commands
| command         | parameters                                | description                                  |
|-----------------|-------------------------------------------|----------------------------------------------|
| timeAfter       | string: time                              | the time the player had on his clock after making the move |
| timeSpent       | string: time                              | the time spent on the move                   |
| highlight       | string: square, string: color, (optional) string: text | highights a square in a color and shows _text_ when hovering over that square *in the position after the move) |
| arrow           | string: from, string: to, string: color   | shows an arrow from a square to another one  |
| diagram         |                                           | show a diagram after this move when exporting the game |
| evaluation      | {string: engine, number: value}           | the evaluation given to the position after the move |