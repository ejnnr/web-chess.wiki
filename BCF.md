# Binary Chess Format

_Note: BCF is specifically designed to store JCF games with annotations like commands. Since JCF is compatible to PGN, BCF can also store pgn games but this isn't necessarily the most space-efficient method._

[[JCF]] is great for storing and transmitting a small number of games becuase it is easy to parse and even readable by humans.
But for large amounts of games it simply takes way too much disk space.
Therefore another format is used for storing games in the MySQL database:
* The move body is a sequence of 2-byte-units
* Each of those units can be either a move or an annotation
* Moves look as follows:
`0 promotion departure(6-bit)  f1 f2 destination(6-bit)`
 * as you can see, a move always starts with 0 to differentiate it from annotations
 * promotion is a 1-bit flag (1 if the move is a promoting move)
 * f1 and f2 are 1-bit flags that are used to identify the piece pormoted to (if promotion is 1) or hold some other useful information otherwise (e.g. castling, en passant,...)
* Annotations look like this:
`1 type (7-bit)  value (8-bit)`
 * type can be NAG, variation start, variation end, comment start, comment end, command start or command end

List of annotation types:
* NAG: 1 => 001
* variation start: 2 => 010
* variation end: 3 => 011
* comment start: 4 => 100
* comment end: 5 => 101
* command start: 6 => 110
* command end: 7 => 111