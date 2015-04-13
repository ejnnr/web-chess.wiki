# JSON Chess Format

This is the draft for the format that will be used for tranferring games between the REST API and the frontend.

## Example game

    {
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

This example only shows some of the possible headers.

## Possible headers

* eventInfo
 * event
 * site
 * eventDate
 * date
 * type
 * board
 * time
 * timeControl
 * startingPosition
* whiteInfo
 * name
 * rating
 * country
 * team
 * title
 * type
* blackInfo
 * name
 * rating
 * team
 * title
 * type
* annotatorInfo
 * name
 * rating
 * contact
 * country
* openingInfo
 * name
 * ECO
* outcome
 * termination
 * result