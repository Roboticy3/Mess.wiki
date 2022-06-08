# Modelling Boards and Pieces
Meshes imported through the instruction readers have to be in .obj format, and have a couple interesting properties in this project.
Imported meshes usually do anything mechanical (mapping the board, physics, etc) with the "first" mesh in the imported file, you can either find this index in the obj file or only import one mesh, better support for working with multiple-mesh obj files will be added in the future.

The origin of the mesh is immensely important to how it behaves. Pieces have their origin places in the center of the square, so making their origin at their "base" is the only way to reliably place them _on_ the board instead of _in_ them

Board builtin variables have settings for the opacity and collision of the board and its pieces. Depending on how the board is shaped and sized, mixing and matching these properties may be necessary. By default, both the board and its pieces have collision and the board is slightly transparent. Pieces can also be given opacity values with multiply by the board's setting if their product is less than 1.0, in which case the piece is instead flagged as opaque to avoid lighting issues.