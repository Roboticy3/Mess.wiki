# Piece Syntax
Pieces have a set of four generalized behaviors which can be used both to describe the actions of regular chess pieces and the actions of custom ones. These behaviors are organizes into the four phases readable by Piece files.

To make a piece, either add to an existing pack in the [Instructions/pieces](https://github.com/Roboticy3/Mess/tree/main/Instructions/pieces) directory or make a new folder there to start a new pack. Then, add the new Piece's mesh to a meshes folder in the pack as a .obj and .mtl file, both with the same name. Finally, create a text file named p_[piece_name].txt, replacing [piece_name] with the name of your Piece.

To give the piece a name and mesh in game, open its text file and start by setting the variable "name" to "[piece_name]" and the variable "mesh" to the path of the mesh inside the piece pack's meshes folder.

From now on p_[piece_name].txt will be referred to as a "Piece file."

## Piece Built-in Variables
Pieces have built-in variables whose values affect their behavior without being explicitly used, but can also be read and updated by Piece files.
 - "name" : The in-game name of the piece. Defaults to "\*name\*".
 - "mesh" : The path to the in-game mesh of the piece, must refer to a .obj file. Defaults to "Instructions/pieces/default/meshes/pawn.obj", the default pawn model.
 - "moves" : Counts the number of moves a piece has. Defaults to 0. Increments by 1 each time the piece is used in a turn.
 - "team" : The index of the team of this piece in the list of teams kept by the board. Defaults to 0.
 - "fx" and "fy" : The x and y coordinates of the forward direction of the piece, updated automatically. Some coordinates in Piece behaviors are referenced as local space and are rotated by these directions relative to the "default" forward direction of 0, 1 ("fx" = 0 and "fy" = 1). For example, if a Piece's forward direction is set to 0, -1, all references to local coordinates will be rotated by 180 degrees. Setting them overrides their Team's forward direction.
 - "px" and "py" : The x and y coordinates of this Piece on the board, updated automatically. Setting them overrides the Board's placement of this Piece.
 - "angle" : The angle, in radians ofc, formed by the Piece's forward direction and the vector 0, 1. Set automatically by the Piece, please do not change this.
 - "lx" and "ly" : The x and y coordinates of this Piece last turn, updated automatically. Defaults to 0 and 0, setting them will only affect their value until the piece moves again, much like px and py override a piece's placement.
 - "ff" : Set to 0 or 1 to indicate if this Piece is capable of friendly fire. Pieces with friendly fire can check friendly squares as if they were enemy squares, and can therefore do things like take friendly squares. Setting it overrides their Team's friendly fire setting.
 - "scale_mode", "rotate_mode" and "translate_mode" : Set to 0, 1, or 2 for default, alternate, or removed influence respectively of the Board over this piece's transforms. For example: if "scale_mode" is set to 2 but the board scales Pieces up, this Piece will remain the same size and appear relatively small. If "rotate_mode" is set to 2, the Piece ignores rotation based on its Board and the orientation of its square in 3d space. "translate_mode" works the same for position. The value 1 for these variables is reserved for if I add another way for the Board to affect a Piece's transforms.
 - "scale" : Multiplies the piece mesh's scale. 
 - "opacity" : Multiplies the opacity of the piece mesh. Defaults to 1. Opacity is the transparency of a model from 0 (invisible) to 1 (solid). Decimal opacities can help with visibility on certain boards.
 - "collision" : Set to 0, 1, or 2 for default, assert no, or assert that this piece's mesh will have collision. Default will inherit the board's properties for piece collision, assert no will ensure this piece does not have collision, and assert will ensure that it does. Pieces with no collision can be flown through when controlling a camera in-game, and pieces with collision cannot.

Pieces with the same in-game name will be assigned the same slots for their mesh, so if you add a piece to a board with the same "name" variable as a piece the board has already defined, it will not be able to acquire its own shape.

## Piece Conditionals
Piece files have one special conditional property, which is that they can check squares for presence and check the variables of other pieces on the board with the following syntax:

```
?1 1 0 #will not evaluate if the square in the 1, 1 direction from this piece is empty or has a non-takeable piece.
#Otherwise, it will evaluate to 0

?1 1 ff = 0 0 #will not evaluate if the square in the 1, 1 direction from this piece is empty or has a non-takeable piece.
#Will also evaluate to an empty vector if the piece in the 1, 1 direction from this piece does not have an "ff" value of 0.
#Otherwise, it will evaluate to 0
```

## Piece Blocks
Piece files have 4 blocks for different behaviors that are abstracted from the mechanics of regular chess to be compatible with other games.
 - "m" : The mark block, used to place selectable marks on the board that this piece can move to.
 - "t" : The take block, used for taking takeable squares
 - "c" : The create block, used for creating other pieces
 - "r" : The relocate block, used for additional movements other than the piece moving from its last position to the selected mark.

Both boards and pieces have the same "opening" or "header" block where their name, model, and variables are defined. This block has to go first. Otherwise, Piece blocks do not have to be written in any particular order. They are processed in a particular order, however. When a piece moved using a particular mark from the mark block, the relocation block is calculated first, then the creation block, then the taking block.

In [p_rook.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/pieces/default/p_rook.txt):
```
#Define the name of the piece in-game as "rook" and its mesh as rook.obj from the pack's meshes folder
rook
meshes/rook.obj
```

### The Mark Block
Each instruction line in the mark block can output 2 or more numbers.

The first two numbers form a direction in which to place a mark, or multiple marks, on the board. This direction is rotated by the piece's angle to create a position on the board to mark, the mark position. 

The last 2 numbers are modes or settings that apply to their line and every line below them until there is a line where they are updated again:

The 3rd number is the "line type," which determines how marks will be laid out on the board from the instruction.
 - "0" (default) : The board will mark every square between this piece and the mark position, and then the mark position. This process will be exited if the board runs into a square that the piece cannot take. This is how pawns and kings move.
 - "1" (jump) : The board will ONLY try to mark the mark position, and will fail if it cannot. This is how knights move.
 - "2" (infinite) : Similar to default, except the board does not stop at the mark position, it will continue generating marks in the same direction until a not takeable position is met.

A position is not takeable if it is covered by a piece that cannot be taken, or if it is out of bounds of the board.

The 4th number is the "move type," which modifies what squares are takeable for this instruction. Empty squares will always be takeable.
 - "0" (default) : Marks generated from this instruction can take pieces on other teams, but not pieces on the same team unless the piece has friendly fire.
 - "1" (weak) : Marks generated from this instruction cannot take any occupied squares. This is how the pawn's forward moves work.
 - "2" (strong) : Marks generated from this instruction can take any square.

Having friendly fire as a mechanic is made slightly redundant by these move types, so it may be removed later.

Here is an example of the opening and mark blocks, in [p_pawn.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/pieces/default/p_pawn.txt):
```
pawn
#the model for the pawn is the default model, so it does not need to be set manually.
double 0 #pawns have 1 double move, this variable keeps track of if double has been moved.

m #begin mark block (end opening block)

#Instrucion index 0
0 1 0 1 #mark 1 square forward with default line (though jump would have an equivalent effect) and weak move type.

#Instruction index 1
?moves < 1 0 2 double 1 #mark 2 squares forward with default line type if the pawn has not moved yet.
#This instruction technically marks 1 square forward as well, but the first mark takes priority.
#Therefore, the first square ahead will always have index 0, while the second will always have index 1

#Instructions with index 2 and 3
#These two lines check the forward diagonals of the pawn for if they contain takeable pieces.
#They also reset the move type to default so the pawn can take pieces with these moves.
?1 1 1 1 0 0 
?-1 1 -1 1 0 0
#One of the main quirks of my code is that the move type has to be reset in both lines and following lines later on.
#This is because if either conditional fail, the board will not see their line type and will not reset it.
#This is true for all conditionals.

#the pawn has other blocks not shown here.
```

Mark instructions that are not successfully interpreted but still have contents will still be indexed. This allows for "dummy" mark instructions that don't do anything but offset the indices of all future instructions by 1.

Also, the En-Passant rule is missing. Most of my friends agreed that this is probably for the best, but I think En-Passant is a great demonstration of a "taking" behavior that chess pieces implicitly use whenever they move over an enemy piece. However, this sort of behavior would be messy to explicitly define without a different block, so taking has its own:

### The Take Block
Each instruction line in the take block can output 2 or more numbers.

The first 2 numbers form a direction in which to remove a piece. This direction is rotated by the piece's angle to create a position on the board to take, the take position. 

The 3rd number is a mode or setting that applies to their line and every line below them until there is a line where they are updated again:
 - "-1" (default) : This take will be executed no matter the mark that a piece moves with.
 - anything else (index) : This take will only be executed if the index of the mark that a piece moves with matches its value.

Here is an example of the take block working with the mark block that finally defines En-Passant in [p_pawn.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/pieces/default/p_pawn.txt):
```
#Starting in mark block
#Instructions with index 4 and 5
?-1 0 double*moves = 1 ?-1 0 team != team -1 1 0 0
?1 0 double*moves = 1 ?1 0 team != team 1 1 0 0

t #begin take block (end mark block)

#Take the square behind the pawn if the move taken has an index of 4 or 5
0 -1 4
0 -1 5
```

Since the third number defaults to -1, but the 3rd number indicates a move which propagates down on lines after it is updated, adding a take instruction that applies to any move after the two above would require and additional -1 at the end to reset the index back to default.

### The Create Block
Each instruction line in the create block can output 3 or more numbers.

The 1st number indicates the type of piece being created. The board keeps an array of piece types, which can then be referenced by this number via their index. For example, in the default board, piece 0 is the pawn, 1 is the rook, 2 is the knight, 3 is the bishop, 4 is the queen and 5 is the king. These values vary from board to board.

The 2nd and 3rd numbers form a direction in which to create a piece. This direction is rotated by the piece's angle to create a position on the board at which to create a piece, the create position.

The 4th number is a mode or setting that applies to their line and every line below them until there is a line where they are updated again:
 - "-1" (default) : This create will be executed no matter the mark that a piece moves with.
 - anything else (index) : This create will only be executed if the index of the mark that a piece moves with matches its value.

Here is an example of a working create block that adds pawn queening in [p_pawn.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/pieces/default/p_pawn.txt):
```
c #begin the create block

#Add the pawn's double and moves variables together to get the total number of squares forward it has travelled.
#In default chess, promotion distance is 6, so check if the sum equals that value.
?double+moves >= 6 4 0 0
```

This is far from a professional implementation of pawn promotion, as professional chess allows players to promote a pawn to anything that fits the situation, usually to avoid a queen-created stalemate. This would require a new behavior that has not yet been implemented, which means that promotions strictly creating queens is how things are going to be for now.

### The Relocate Block
Each instruction line in the relocate block can output 5 numbers.

The first 4 numbers represent a square to relocate a piece from and the square to relocate it to.

The 5th number is a mode or setting that applies to their line and every line below them until there is a line where they are updated again:
 - "-1" (default) : This relocate will be executed no matter the mark that a piece moves with.
 - anything else (index) : This relocate will only be executed if the index of the mark that a piece moves with matches its value.

Here is an example of the relocation block working with the mark block to allow kings to castle in [p_king.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/pieces/default/p_king.txt)
```
#Starting in the mark block
#Instructions 8-11 are for castling

#Check to the right for two empty squares and a rook that hasn't moved
?moves = 0 ?3 0 moves = 0 2 0
#Check to the left for three empty squares and a rook that hasn't moved
?moves = 0 ?!-3 0 ?-4 0 moves = 0 -2 0

#Horizontal negative of the above
?moves = 0 ?-3 0 moves = 0 -2 0
?moves = 0 ?!3 0 ?4 0 moves = 0 2 0

#The two squares closest to the King do not need to be checked because the board will run into pieces while trying to place this mark and fail.
#Weak take type is not enforced here because I thought it would be funny if kings could take an enemy piece two squares away when castling. 
#Fixing this would be as simple as adding "0 1" to each of the castling instructions.

r #begin relocation block
#Attach behaviors to relocate the appropriate rook for mark Instructions 9-12
1 0 -1 0 8
-2 0 1 0 9
-1 0 1 0 10
2 0 -1 0 11
```

Notes on relocation:
 - Relocation does not effect a piece's move count, but does update lx and ly.
 - Relocation from 0 0 to x y will move the piece from which this instruction originated, after the piece makes its regular move, so a piece with a mark 0 1 and a relocation 0 0 0 1 attached to that mark will move 1 forward, then another forward.
 - Relocation theoretically allows for multiple relocations strung together, like above but with multiple relocations starting with 0 0 in a row, but this was not implemented because it is better emulated by a single relocation and a string of takes.