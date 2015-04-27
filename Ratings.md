# Ratings

Ratings are a JSON array of rating objects. Each rating object has a `name` and a `value` property, `name` being a string and `value` being a number.

The following names are supported:
* `ELO`
* `Rapid` (FIDE)
* `Blitz` (FIDE)
* `USCF`
* `DWZ`
* `ECF`
* `ICCF`

**Example:**
```JSON
[
    {
        "name": "ELO",
        "value": 1894,
    },
    {
        "name": "USCF",
        "value": 1903
    }
]
```