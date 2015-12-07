# Binary Chess Format

_Note: BCF is specifically designed to store JCF games with annotations like commands. Since JCF is compatible to PGN, BCF can also store pgn games but this isn't necessarily the most space-efficient method._

[[JCF]] is great for storing and transmitting a small number of games becuase it is easy to parse and even readable by humans.
But for large amounts of games it simply takes way too much disk space.
Therefore another format is used for storing games in the MySQL database:
* The move body is a sequence of 1- or 2-byte-units
* Each of those units can be either a move or an annotation
* Moves have always two bytes and look as follows:
`0 promotion departure(6-bit)  f1 f2 destination(6-bit)`
 * as you can see, a move always starts with 0 to differentiate it from annotations
 * promotion is a 1-bit flag (1 if the move is a promoting move)
 * f1 and f2 are 1-bit flags that are used to identify the piece pormoted to (if promotion is 1) or hold some other useful information otherwise (e.g. castling, en passant,...)
* Annotations have always one byte and look like this:
`1 type(7-bit)`
 * Most of them start a sequence of bytes that is handled differently

List of annotation types:
* NAG: 1 => 001
 * the next byte is the NAG value
* variation start: 2 => 010
 * directly followed by a move
* variation end: 3 => 011
* comment start: 4 => 100
 * starts a utf-8 encoded string
 * stops when it finds 0b00000000
* command start: 6 => 110
 * This is only used for custom commands that are not supported with a own annotation type (see below)
 * TODO: define format
* command end: 7 => 111

The following commands have their own annotation type:
* timeAfter
 * the following two bytes are the time in seconds
* timeSpent
 * the following two bytes are the time in seconds
* highlight
 * square(1 byte, only last three bits are used) color(3 byte, RGB) [commentStart comment commentEnd]
* arrow
 * arrow(1 byte, last three bits dest, three bits before departure) color(3 byte, RGB)
* diagram
 * no following bytes
* evaluation
 * value in centipawns(2 bytes) [commentStart engine name commentEnd]