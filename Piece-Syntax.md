# Piece Syntax
Pieces have a set of four generalized behaviors which can be used both to describe the actions of regular chess pieces and the actions of custom ones. These behaviors are organizes into the four phases readable by Piece files.

To make a piece, either add to an existing pack in the [Instructions/pieces](https://github.com/Roboticy3/Mess/tree/main/Instructions/pieces) directory or make a new folder there to start a new pack. Then, add the new Piece's mesh to a meshes folder in the pack, and create a text file named p_[piece_name].txt, replacing [piece_name] with the name of your Piece.

Open the text file, the first couple lines contain (in no particular order) the in-game name of the piece, the path to the mesh of the piece (meshes/[mesh_name].obj), and any variables you wish to initialize before any behaviors are processed.

## Piece Built-in Variables
Pieces have built-in variables whose values affect the behavior of the pieces without explicitly used later.
 - "moves" : Counts the number of moves a piece has. Increments by 1 each time the piece is used in a turn.
 - "fx" and "fy" : The x and y coordinates of the forward direction of the piece, updated automatically. Some coordinates in Piece behaviors are referenced as local space and are rotated by these directions relative to the "default" forward direction of 0, 1 ("fx" = 0 and "fy" = 1). For example, if a Piece's forward direction is set to 0, -1, all references to local coordinates will be rotated by 180 degrees. Setting them overrides their Team's forward direction.
 - "px" and "py" : The x and y coordinates of this Piece on the board, updated automatically. Setting them overrides the Board's placement of this Piece.
 - "angle" : The angle, in radians ofc, formed by the Piece's forward direction and the vector 0, 1. Set automatically by the Piece, please do not change this.
 - "ff" : Set to 0 or 1 to indicate if this Piece is capable of friendly fire. Pieces with friendly fire can check friendly squares as if they were enemy squares, and can therefore do things like take friendly squares. Setting it overrides their Team's friendly fire setting.
 - "scale_mode", "rotate_mode" and "translate_mode" : Set to 0, 1, or 2 for default, alternate, or removed influence respectively of the Board over this piece's transforms. For example: if "scale_mode" is set to 2 but the board scales Pieces up, this Piece will remain the same size and appear relatively small. If "rotate_mode" is set to 2, the Piece ignores rotation based on its Board and the orientation of its square in 3d space. "translate_mode" works the same for position. The value 1 for these variables is reserved for if I add another way for the Board to affect a Piece's transforms.
 - "scale" : Multiplies the piece's scale in 3D space. 
 - "opacity" : Multiplies the opacity of this piece's model. 

## Piece Conditionals
Piece files have one special conditional property, which is that they can check squares for presence and check the variables of other pieces on the board with the following syntax:

```
?1 1 0 #will evaluate to an empty vector if the square in the 1, 1 direction from this piece is empty.
#Otherwise, it will evaluate to 0

?1 1 ff = 0 0 #will evaluate to an empty vector if the square in the 1, 1 direction from this piece is empty.
#Will also evaluate to an empty vector if the piece in the 1, 1 direction from this piece does not have an "ff" value of 0.
#Otherwise, it will evaluate to 0
```

## Piece Blocks
Piece files have 4 blocks for different behaviors that are abstracted from the mechanics of regular chess to be compatible with other games.
 - "m" : The mark block, used to place selectable marks on the board that this piece can move to.
 - "t" : The take block, used for taking takeable squares
 - "c" : The create block, used for creating other pieces
 - "r" : The relocate block, used for additional movements other than the piece moving from its last position to the selected mark.

Both boards and pieces have the same "opening" or "header" block where their name, model, and extra variables can be defined. This block has to go first. Otherwise, Piece blocks do not have to be in any particular order.

In p_rook.txt:
```
rook
meshes/rook.obj

m #begin mark block
0 1 2 #create a mark one square in the direction 0, 1 with line type 2
1 0
0 -1
-1 0
```

### The Mark Block
The mark block can contain up to 4 numbers. 

The first two numbers form a direction in which to place a mark, or multiple marks, on the board. This direction is rotated by the piece's angle to create a position on the board to mark, the mark position. 

The last two numbers are modes or settings that apply to their line and every line below them when they are set:

The third number is the "line type," which determines how marks will be laid out on the board from the instruction.
 - "0" (default) : The board will mark every square between this piece and the mark position, and then the mark position. This process will be exited if the board runs into a square that the piece cannot take. This is how pawns and kings move.
 - "1" (jump) : The board will ONLY try to mark the mark position, and will fail if it cannot. This is how knights move.
 - "2" (infinite) : Similar to default, except the board does not stop at the mark position, it will continue generating marks in the same direction until a not takeable position is met.

A position is not takeable if it is covered by a piece that cannot be taken, or if it is out of bounds of the board.

The fourth number is the "move type," which modifies what squares are takeable for this instruction. Empty squares will always be takeable.
 - "0" (default) : Marks generated from this instruction can take pieces on other teams, but not pieces on the same team unless the piece has friendly fire.
 - "1" (weak) : Marks generated from this instruction cannot take any occupied squares. This is how the pawn's forward moves work.
 - "2" (strong) : Marks generated from this instruction can take any square.

Having friendly fire as a mechanic is made slightly redundant by these move types, so it may be removed later.

Here is an example of the opening and mark blocks, in p_pawn.txt:
```
pawn
#the model for the pawn is the default model, so it does not need to be set manually.
double 0 #pawns have 1 double move, this variable keeps track of if double has been moved.

m
0 1 0 1 #mark 1 square forward with default line (though jump would have an equivalent effect) and weak move type.

?moves < 1 0 2 double 1 #mark 2 squares forward with default line type if the pawn has not moved yet.
#This instruction technically marks 1 square forward as well, but the first mark takes priority.
#Therefored, the first square ahead will always have index 0, while the second will always have index 1

?1 1 1 1 0 0 
?-1 1 -1 1 0 0
?-1 0 double = 1 ?moves = 1 -1 1 0 0
?1 0 double = 1 ?moves = 1 1 1 0 0

#the pawn has other blocks not shown here.
```