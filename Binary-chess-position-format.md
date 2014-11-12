To make searching large databases faster, every game is saved in two different formats:
1. as moves, e.g. "e2e4,e7e5,..."
2. as a list of positions.
The format of this second method is described here.

Nothing: 0
white king: 1
white queen: 2
white rook: 3
white bishop: 4
white knight: 5
white pawn: 6
black king: 7
...
black pawn: 12

position: piece0 * 13^0 + piece1 * 13^1 + ... + piece63 * 13^63