# Welcome to the Chess wiki!!

***

## Teams
### Game Name- Chess

Team Members- Neil Dedhia, Alex Haider <br />
<br />
## Overview Screens And Flow <br />
<br />
The history of chess can be traced back nearly 1500 years, although the earliest origins are uncertain. The earliest predecessor of the game probably originated in India, before the 6th century AD; a minority of historians believe the game originated in China. From India, the game spread to Persia. When the Arabs conquered Persia, chess was taken up by the Muslim world and subsequently spread to Southern Europe. In Europe, chess evolved into roughly its current form in the 15th century.
<br />

## Game Screen and Flow
![Diagram](https://i.imgur.com/kfQaCl2.png)
## Gameplay of Chess
1. Click either one player or two player <br />
<img width="200" alt="1" src="https://i.imgur.com/bdNvftE.jpg">
<br/>
2. You will be assigned either black or white and you have to move pieces, every piece moves in a particular sequence. <br/>
<img width="200" alt="2" src="https://i.imgur.com/b1MbDd3.jpg">
<br/>
3. Result of the game. <br />
<img width="200" alt="3" src="https://i.imgur.com/ep6eaKw.jpg">
<br/>
4. You can also select options where you’ll get various features and you can change it on your own convenience. <br />
<img width="200" alt="4" src="https://i.imgur.com/Nv7FVF7.jpg">
<br/>

## Gameplay
### Rules

The rules of chess may seem complicated at first, but they're actually quite simple. Chess is a board game played between two players – White and Black – who alternate turns. White always moves first, and the players move one piece at a time until one side captures the enemy's king.

### Pieces

•	Chess uses six pieces, each of which moves in a specific way. All pieces share some common traits. No piece is allowed to land on a square occupied by a friendly piece. If a piece lands on a square occupied by an enemy piece, that enemy is captured and removed from the board. With the exception of the knight, pieces are not allowed to jump over other pieces. <br/>
•	The rook usually looks like a small tower. It moves in a straight line horizontally or vertically for any number of squares. <br/>
•	The bishop moves in a straight line diagonally for any number of squares. <br/>
•	The queen, the most powerful piece in chess, can move any number of squares in a straight line horizontally, vertically or diagonally. <br/>
•	The king can also move in any direction, including diagonally, but it can only move one square at a time. <br/>
•	The knight, which usually looks like a horse, moves in an irregular, L-shaped pattern. From the center of the board, the knight can move to eight different squares. Though the knight can leap over other pieces, it doesn't capture pieces it jumps over; it only captures a piece on a square it lands on. <br/><br/>
Each player will get its chances, the player can only move a piece at a time.<br/>
Every pieces have different sequences as mentioned above.<br/>
The motive of the player is to destroy the king of the other player if it does then the person wins the game.<br/>
<img width="350" alt="6" src="https://i.imgur.com/dqX9DlF.jpg">
<br/>

## User Interface
The game is played on a chessboard, consisting of 64 squares: eight rows and eight columns. The squares are alternately light (white) and dark colored. The board must be laid down such that there is a black square in the lower-left corner. To facilitate notation of moves, all squares are given a name. From the view of the white player, the rows are numbered 1, 2, 3, 4, 5, 6, 7, 8; the lowest row has number 1, and the upper row has number 8. The columns are named, from left to right, a, b, c, d, e, f, g, h. A square gets a name, consisting of the combination of its column-letter and row-number, e.g., the square in the lower left corner (for white) is a1. <br/>
<img width="700" alt="7" src="https://i.imgur.com/usih1O0.png">
<br/>
Alternately, the players make a move, starting with the white player (the player that plays with the white pieces.) A move consists of moving one of the pieces of the player to a different square, following the rules of movement for that piece - there is one special exception, named castling, where players move two pieces simultaneously. 
<br/>
A player can take a piece of the opponent by moving one of his own pieces to the square that contains a piece of the opponent. The opponents piece then is removed from the board, and out of play for the rest of the game. 
## Assets
### Images
•	Images of different pieces <br/>
•	Chess board (black and white) <br/>
•	Background <br/>
•	Players image <br/>
### Audio
•	Background sound <br/>
•	Start, win, draw, lose game sound <br/>
•	Pieces sound while moving or taking each turn. <br/>

## List all file description


File | Description
------------ | -------------
chessgui.h chessgui.cpp | The chessgui files provide the Graphical User Interface; you probably will not have to edit these files.
chess.h chess.cpp  | This is the GUI frontend that you will modify. It contains functions to access the GUI such as placing pieces, highlighting squares, dealing with user mouse clicks, etc.
messagebox.h messagebox.cpp inputbox.h inputbox.cpp buttonbox.h buttonbox.cpp  | Messagebox, inputbox, and buttonbox classes provide support for various simple dialog boxes. These functions are invoked using the Chess::messagebox, Chess::inputbox, and Chess::buttonbox functions.
makefile | This example makefile has been included which will compile all the files provided. Please look through the makefile.
chess.tgz  | A compressed tar file containing all the above files. You will need to download this file into your chess project directory and extract it.

## Functions used

•		`void top_label_set_text(const char *text); `
This function sets the label at the top of the board. <br/>
•	`void bottom_label_set_text(const char *text); `
This function sets the label at the bottom of the board. <br/>
•	`void info_area_clear(); `
This function clears the information area of the UI. <br/>
•	`void info_area_put_text(const char *text); `
This function adds the text into the information area of the UI. <br/>
•	`void input_box_clear(); `
This function clears the input box of the UI. <br/>
•	`const char *input_box_get_text(); `
This function returns the information that is in the input box. <br/>
•	`void place_piece(int c, int r, int piece);`
This function places a piece on the board at row r and column c. piece is an int cooresponding to which piece to place on the board. A list of these values can be found in the chess.h include file. <br/>
•	`void clear_piece(int c, int r);`
This function clears a piece on the board at row r and column c. <br/>
•	`void highlight_square(int c, int r, int color);`
This function places a highlight on a given square at row r and column c. color is the color to set the tile to. It is a hexidecimal number with the format 0xRRGGBB. (Note: BLUE_SQUARE defined in chessinclude.h is a good color to use). <br/>
•	`void unhighlight_square(int c, int r);`
This function removes a highlight from a given square. <br/>
## Bugs 
•	the game doesn’t get recorded at times <br/>
•	the game doesn’t resume where it is paused. <br/>
## Extensions
•	Add storage options to record more number of games. <br/>
•	Link the storage options with drives.<br/>
•	Add more background themes and add various colours. <br/>
