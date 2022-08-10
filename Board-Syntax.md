# Board Syntax
Boards have 3 ordered stages to their creation, which describe the shape of the board, the teams on it, and the pieces inhabiting those teams. Future builds will have a 4th stage for win conditions.

To make a board, make a new folder named [board_name]. Somewhere inside the folder, have a text file name b_[board_name].txt, and a .obj and .mtl file with the same name to represent the mesh. Usually the mesh is in a separate folder inside the board's folder called meshes. Replace [board_name] with the name of your board, these conventions are not enforced.

To give a board a name and mesh in-game, open its text file and start by setting the variable "name" to "[board_name]" and the variable "mesh" to the path of the .obj file inside the board's folder.

From now on, b_[board_name].txt will be referred to as a Board file.

## Board Built-in Variables
Boards have built-in variables whose values effect their behavior without being explicitly used, but can also be read and updated by Board files.
* "name" : The in-game name of the board. Defaults to "\*name\*".
* "mesh" : The path to the in-game mesh of the board, must refer to a .obj file. Defaults to "Instructions/default/meshes/default.obj", a flat plane.
* "scale" : The scale multiplier of the board's mesh. Defaults to 1.
* "opacity" : The opacity of the board's mesh. Defaults to 0.6. Opacity is the transparency of a model from 0 (invisible) to 1 (solid). Decimal opacities can help with visibility on certain boards.
* "collision" : Set to 0 or 1 for the board to not have or have collision respectively. Objects with no collision can be flown through in-game by a player camera, and object with collision cannot.
* "piece_scale" : The same as "scale", but for pieces.
* "piece_opacity" : The same as "opacity", but for pieces.
* "piece_collision" : The same as "collision", but for pieces.
* "turn" : The turn of the board, the total amount of moves all teams have made in total.

The variables prefixed by "piece_" can all be overriden or multiplied by the variables of individual pieces as described in the [Piece Syntax](https://github.com/Roboticy3/Mess/wiki/Piece-Syntax) page.

## Board Blocks
Board files have 3 blocks abstracted from the mechanics of a regular chess board to be compatible with other games.
 - "b" : The Bound block, defines the shape of the board.
 - "t" : The Team block, defines the list of teams kept by the Board. If left out of a Board file, the board will automatically generate a white and black team facing in opposing directions.
 - "g" : The Game block, defines piece types and instruction for placing pieces on the board at the start of the game.

Both boards and pieces have the same "opening" or "header" block where their name, model, and extra variables can be defined. All Board blocks have to be defined in the order described above.

In [b_infinite.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/infinite/b_infinite.txt):
```
#b_infinite is one of the cases where I though the in-game name would make more sense as loop, and broke the naming convention to reflect that
name loop

mesh meshes/loop.obj
```

### The Bound Block
Each instruction in the Bound block can output 4 numbers

The first 2 numbers represent one corner of a rectangular area or tiles on the board to be considered in-bounds. 

The last 2 numbers represent the other corner of this area. The board automatically sorts these numbers into bottom left and top right corners.

Multiple areas (called Bounds in the code) can be defined on different lines of the Bound block. Any squares within these bounds, including the corners, are considered "inside" the board, and are otherwise considered "outside". Pieces cannot be created or moved to an outside square.

After the bound block, the board finds the bottom left-most and the top right-most corners out of all the bounds and uses them to define the scale of the checkerboard texture on the board. The board's mesh will then have the scaled texture wrapped to its uv map. In layman's terms, the total coverage of the areas in this block determine how fine and small individual squares of the checkerboard will appear in game. 

If you do know about uv unwrapping, make sure to include all of the areas described in this block in the uvs contained by the surface of the board's mesh, where the uv of any given square is the square's position divided by the size of the texture scale.

Example of the Bound block in [b_cube.txt](https://github.com/Roboticy3/Mess/blob/main/Instructions/cube/b_cube.txt)
```
b

#area spanning from (5, 0) to (9, 19), a 5x20 rectangle
5 0 9 19

#area spanning from (0, 5) to (14, 9), corners are sorted from (14, 5) and (0, 9) into bottom left and top right corners. 
14 5 0 9
```

These bounds create an upside-down cross shape which wraps into a cube, making b_cube's six faces each have a 5x5 grid of squares.
The bottom left-most and top right-most corners of these bounds are (0, 0) and (14, 19), and there are many squares in that area that are outside of the board. So, applying these bounds to flat board would cause many areas to be inaccessible.

Playes on b_cube would not see these inaccessible areas as long as the cube has uvs matching the bounds defined above, but the areas are still there. The affect of this is that edges that wrap together are not actually next to each-other according to the board, and piece will not be able to move across them. The solution is obvious: invisible portals.