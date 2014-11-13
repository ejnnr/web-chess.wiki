_To make searching large databases faster, every game is saved in two different formats:_
_1. as moves, e.g. "e2e4,e7e5,..."_
_2. as a list of positions._
_The format of this second method is described here._

_Nothing: 0_
_white king: 1_
_white queen: 2_
_white rook: 3_
_white bishop: 4_
_white knight: 5_
_white pawn: 6_
_black king: 7_
_..._
_black pawn: 12_

_position: piece0 * 13^0 + piece1 * 13^1 + ... + piece63 * 13^63_

**EDIT: This would probably take too much space. Maybe we'll only save the games as a list of moves. But we'll worry about that later.**