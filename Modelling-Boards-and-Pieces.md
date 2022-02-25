# Modelling Boards and Pieces
Meshes imported through the instruction readers have to be in .obj format, and have a couple interesting properties in this project.
Imported meshes usually do anything mechanical (mapping the board, physics, etc) with the "first" mesh in the imported file, you can either find this index in the obj file or only import one mesh, better support for working with multiple-mesh obj files will be added in the future.

The origin of the mesh is immensely important to how it behaves. Pieces have their origin places in the center of the square, so making their origin at their "base" is the only way to reliably place them _on_ the board instead of _in_ them

Piece instructions have [built in variables](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces#piece-builtin-variables) which allow for them to ignore various transformations imparted on them by their BoardMesh owner, using these can lead to some strange behavior, but if you wanted to make, say, poker, where the cards only move under certain conditions, so [translate_mode](https://github.com/Roboticy3/Mess/wiki/Writing-Boards-and-Pieces#piece-builtin-variables) would have to change over time.

Board instructions will have a built in variable in the future for changing the opacity of their BoardMesh