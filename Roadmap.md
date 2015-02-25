# Roadmap
This is a document where the next things to do can be collected. If you have any concrete idea or problem, please use the issue tracker instead. This is only for rough ideas.

## The Frontend
The Frontend will be similar to the interface of programs like Chessbase or SCID - although it should be a little bit more intuitive than the latter. 
For displaying the chessboard chessboard.js will be used, for the chess logic chess.js.

## The AJAX part
The Frontend has quite a lot of components which are loaded via AJAX:
* a list of databases the user has access to
* a list of games once a database is selected
* a specific game once it is selected from the list
* search results
* saving changes to a game
* creating new games from scratch
* importing a pgn file

## The PHP backend