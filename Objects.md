# [Objects](https://github.com/Roboticy3/Mess/tree/main/Objects)
The Objects folder is one of the few design decisions I am very firm on keeping around into the future of the project. The folder divides gdscript files into ones having to do with the board, player, and more general utilities.

## [Objects/Board](https://github.com/Roboticy3/Mess/tree/main/Objects/Board)
### [BoardConverter](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/BoardConverter.gd)
BoardConverter is a collection of static methods related to the board.

### [Board](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Board.gd)
Board is the internal logic controller for the board in game. There should only theoretically be one active at a time but I kept the class methods non-static for the time being in case that changes. Board contains a dictionary of pieces keyed by their position, arrays of teams, players and piece types, board properties initialized from its [board instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces#board-stages-and-builtin-variables) and will eventually grow into an all-purpose logic controller for things like computing checkmates.

### [BoardMesh](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/BoardMesh.gd)
BoardMesh handles visual and physical aspects of the board like collision shape, material, and the transforms of pieces. A BoardMesh composes a Board object generated from a file path, and BoardMesh is responsible for opening a file for its Board to load. BoardMesh then also functions as a wrapper for its Board, allowing Player objects to interface with the Board without modifying it directly.

### [Bound](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Bound.gd)
A Bound is a 2d rectangle containing methods relevant to intersections with itself. This is the class of object that is instantiated from the b phase of a [board instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces#board-stages-and-builtin-variables) file.

### [Portal](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Portal.gd)
An unfinished class that composes two Bound objects, the portal will teleport a piece's move and change its direction to allow for traversal of non-continuous boards.

### [Team](https://github.com/Roboticy3/Mess/tree/main/Objects/Team.gd)
A team has a set of pieces belonging to it, a color, and properties for whether it has friendly fire, its forward direction, and an Array of Players which can interact with its pieces.

## [Objects/Pieces](https://github.com/Roboticy3/Mess/tree/main/Objects/Pieces)
### [Piece](https://github.com/Roboticy3/Mess/tree/main/Objects/Pieces/Piece.gd)
A Piece handles the internal logic for a piece, and sends instructions the Board for which available squares to try and mark and other instructions generated from the [piece instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces#piece-stages-and-builtin-variables) file. Currently, it doesn't actually do much other than store the piece's position and custom properties.

### [PieceMesh](https://github.com/Roboticy3/Mess/tree/main/Objects/Pieces/PieceMesh.gd)
PieceMesh handles the visual and physical aspects of a piece. PieceMesh aggregates a Piece object and is instantiated as a child Node of BoardMesh. Like BoardMesh, PieceMesh composes a Piece, but does not necessarily function as its wrapper, since both can be accessed by BoardMesh and a BoardMesh is largely responsible for synchronizing their states.

## [Objects/Player](https://github.com/Roboticy3/Mess/tree/main/Objects/Player)
Currently consists of only one script handling the movement of the player via a Camera and spherical Shape for colliding with the world. Currently Player.gd uses a custom system for handling inputs which needs to be worked on.

## [Objects/Geometery](https://github.com/Roboticy3/Mess/tree/main/Objects/Geometery)
### [Triangle](https://github.com/Roboticy3/Mess/tree/main/Objects/Triangle.gd)
A geometric class used for computing data about triangles (e.g. barycentric coords, area, etc.).
### [DuplicateMap](https://github.com/Roboticy3/Mess/tree/main/Objects/DuplicateMap.gd)
Instantiates and wraps a PoolRealArray Dictionary of PoolIntArrays representing vertex data and the vertex indices of an input MeshDataTool sharing that data.
### [MeshGraph]((https://github.com/Roboticy3/Mess/tree/main/Objects/MeshGraph.gd)
Instantiates graphs of faces and verts as Arrays from an input MeshDataTool and DuplicateMap.

## [Objects/Instructions](https://github.com/Roboticy3/Mess/tree/main/Objects/Instruction)
### [Instruction](https://github.com/Roboticy3/Mess/tree/main/Objects/Instruction.gd)
An Instruction object consists of a single line of text read from an [instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces) file. The Instruction object is responsible for looking at variable tables relevant to the line, formatting it based on those values and syntax, and computing an array of floats from its contents.

### [Reader](https://github.com/Roboticy3/Mess/tree/main/Objects/Reader.gd)
A Reader object is a functional object with a text file input, Boards and Pieces use it by passing their own methods as strings in the constructor, and then Reader uses those methods to assign data to the user object via a text file. This object is responsible for the phase or stage style syntax splitting up Board and Piece files.

