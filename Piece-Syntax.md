# Pieces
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