# [Objects](https://github.com/Roboticy3/Mess/tree/main/Objects)
The Objects folder is one of the few design decisions I am very firm on keeping around into the future of the project. The folder divides gdscript files into ones having to do with the board, player, and more general utilities.

## [Objects/Board](https://github.com/Roboticy3/Mess/tree/main/Objects/Board)
### [BoardConverter](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/BoardConverter.gd)
BoardConverter is likely to be moved to Objects general in the future, as it has become the main static utility for other scripts throughout the growth of the project. The functions in this file will always be in need of optimization.

### [Board](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Board.gd)
Board is the internal logic controller for the board in game. There should only theoretically be one active at a time but I kept the class methods non-static for the time being in case that changes. Board contains a dictionary of pieces keyed by their position, arrays of teams, players and piece types, board properties initialized from its [instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces) and will eventually grow into an all-purpose logic controller for things like computing checkmates.

### [BoardMesh](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/BoardMesh.gd)
BoardMesh handles visual and physical aspects of the board like collision shape, material, and the transforms of pieces. The Board object has a compositional relationship to BoardMesh, and BoardMesh is responsible for opening a file for its Board to load. 

### [Bound](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Bound.gd)
A Bound is a 2d rectangle containing methods relevant to intersections with itself. This is the class of object that is instantiated from the b phase of a board [instruction](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces) file.

### [Portal](https://github.com/Roboticy3/Mess/tree/main/Objects/Board/Portal.gd)
An unfinished class that composes two Bound objects, the portal will teleport a piece's move and change its direction to allow for traversal of non-continuous boards.
