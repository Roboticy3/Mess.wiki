## General tips
Boards and Pieces are typically named b_name.txt and p_name.txt, and they define the various behaviors of a game.
Terms are always separated by spaces.

Boards are kept in a folder along the lines of name/b_name.txt
Pieces and meshes are kept in folders name/meshes/ and name/pieces, not sure if these work yet because I've only been using pieces in default, which boards call with default/p_piecename.txt

## Similarities and Differences Between Boards and Pieces
 - Board files define how the board will look and how pieces will be laid out and traverse across it.
 - Piece files define how a piece will look and how it will behave
 - A `#` character in both will stop a line from being read any further, and prompt a skip to the next line.
 - Both are separated out into "stages" starting from -1 and changed with lines consisting of single character commands (e.g. `b` or `g`)
 - Both have tables of variables which can be defined and updated in certain stages, both can do so in the first stage.

`board_name #stage -1 is a metadata phase for naming board and referencing mesh path`

`mesh.obj #reference the path to the mesh that the board/piece will use`

`variable 0 #initializes a var "variable" with value of zero, only floats are supported right now`

## Board Stages and Builtin Variables

`b #stage 1, define the shape of the board as an array of 2D rectangles called bounds (see code in Bound.gd)`

`0 0 7 7 #values are inputted as floats and interpreted depending on the stage, these 4 create a bound between 0 0 and 7 7`

`?1 < 2 ?3 > 2.1+0.1 8 0 7 15 #conditionals can precede a statement and stop the statement from being evaluated if they evaluate to false` 

`#Stacking conditionals like above is equivalent to an AND statement`

`#algebraic expressions with no spaces can also be evaluated`

`?2%2 <= 0 8 0 15 7`

The maximum and minimum corners of the board are mapped between (0, 0) and (1, 1) in the uvs of the imported mesh, determining how the checkerboard texture is laid out on the board. Just because a square is visible on the board does not mean it is in-bounds. 

`p #stage 2, UNFINISHED, is supposed to make portals from one set of squares to another from two bounds and a change in direction`

`This this will allow for functional boards on cubes or any object than cannot be smoothly unwrapped without compromising appearance`

`t #stage 3, define the teams on the board with three floats for RGB color, two integers for their Vector2 forward direction on the board,`

`#and one integer param for friendly fire, setting to 1 will enable pieces to capture each other and 2 will make the team unplayable`

`1 1 1 0 1 0 #create white team facing up with no friendly fire`

`#white and black teams are created implicitly if the team phase is skipped`

`0.5 0.2 0.7 1 -1 1 #let your imagination run wild`

`g #stage 4, define the piece types and how many of which will be laid out`

`a.txt`

`b.txt`

`...`

`#define an array of piece types to call from with an integer when placing a piece`

`0 0 0 1 #4-5 integers to create piece, the first calls the team from the team array (so zero is the white team created earlier)`

`0 1 2 5 #the second number picks the piece type, this one will load its behaviors from b.txt`

`0 0 6 2 1 #the third and fourth numbers are the piece's position on the board and optional fifth number toggles "symmetry" which will copy the piece,`

`#increase its team index by 1 (modulo team count), and rotate it 180 degrees around the center of the board, here that implicitly creates the instruction 1 0 8 13`

`1 0 6 3 #symmetry will still be executed for this piece, but not the next one, which toggles it off`

`1 0 0 0 0`

Look at b_default.txt for an example of a functioning board.

## Board builtin variables
Board variables can only be updated in stage -1, but pieces in future builds may be able to access and update board variables

`scale 1 #default 1, scale multiplier of the board`

`piece_scale 0.2 #default 0.2, scale multiplier of pieces on the board`

## Piece Stages and Builtin Variables
Pieces have files that determine how they move and look.
Every vector mentioned here really denotes a position relative to the piece's position and forward direction's rotation from the default of 0 1, so changing a piece's forward direction or position mid-game can change its behavior.

`m #marking stage 1, this phase will return an array of available squares to move to in later build, automatically considering blocking and out-of-bounds and stuff`

`?1 1 1 1 #pieces can check positions relative to themselves to see if they are a capturable tile using the syntax here.` 
`#This represents something like a pawn checking its left diagonal for a possible capture`

`?1 1 moves = 1 #checks the vector 1, 1 from this piece's position for a piece`
`#if a piece is found, THEIR property "moves" is used in the comparison, not this piece's. This reformats any subsequent variables with the values at (1, 1) from the current piece until another similar conditional is called`

`#either of these square-related checks will not return a vector if the square is empty`

`1 1 0 1 #up to 2 extra numbers can be added onto marks`
`#the first is the line type, 0 will find the shortest path from the piece to the mark and mark everything along the way, 1 will do the same but will not stop until it runs into another piece or exits the board, and 2 will jump to the target mark`

`0 1 distance_traveled 1 #adds the mark 0 1,`
`#selecting this mark as the piece's move updates/creates its variable distance_traveled with the value 1.0,`

`#The following phases are all WIP`
`t #taking stage 2, pieces automatically capture anything in the position they move to, but extra takes can be added relative to the piece's new position`

`0 -1 #this will try to capture the square behind the piece's new position`

`c #create stage 3, create pieces relative to the new position`

`?distance_travelled >= 7 4 0 0 #properties on pieces or boards can be checked as if they were any other float,`
`#the three numbers here are the type of piece to be created (4 on a default board is queen) and its location (0 0 will overwrite this piece on the board)`
`#This system will effectively enable mechanics like promotion`

`r #relocate stage 4, move piece relative to its new position`

`-movex -movey #movex and movey are builtin variables for the last move of the piece,` 
`#this instruction will form a sort of "laser chess" behaviour, where the piece will move back to its starting position after taking whatever was there`

## Piece Builtin variables

`key 0 #if key is 1, the piece will be treated like a king and can be checkmated,` 
`#if key is 2, the piece will be treated like a king that must be captured to win the game.`

`moves 0 #moves keeps track of the number of moves a piece has made, updates automatically`

`fx 0`

`fy 0 #the forward direction of the piece as two integers`

`px 0`

`py 0 #the position of the piece on the board`

`#these properties determine how much the piece will respect the board's requests for transforming it around in space.`
 
`#set any to 2 and that transformation will not be applied to the piece's model as it move.`

`scale_mode 0`

`rotate_mode 0`

`translate_mode 0` 

`#scale_mode 1 will make the piece scale dynamically depending on the size and shape of its square in future versions.`

`scale 1.0/3.0 #scale multiplier for the piece model`