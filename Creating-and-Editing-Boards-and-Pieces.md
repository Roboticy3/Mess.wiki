# Introduction
Though I don't expect it to get very popular, Mess is ultimately going to be about user-generated content. Because of this, a lot of my work in the project has gone into not just making systems for customizing boards and pieces in Godot, but for creating my own using nothing but relocated .obj files and text documents.

The end result is a little underwhelming, the interpreter rules for writing boards and pieces never throws an error, and instead just chugs along in confusion when you do something wrong. There is currently no syntax highlighting or visual editor, so making boards or pieces takes some patience. Also, most of the features of the piece interpreter are still under development. To avoid constant wiki updates, I'm still going to write them down but just with a quick mention that they aren't in the game yet.

# Making a Board
A board is defined by the following file structure:

 - Instructions/[board name] (folder) 

     - b_[board name].txt

     - meshes (folder)

       - [board name].obj

       - [board name].mtl

The folder [board name] is placed in the [Instructions](https://github.com/Roboticy3/Mess/tree/main/Instructions) folder, or wherever pieces are also stored, and the board is loaded from the file path of its folder.

b_[board name].txt determines the behavior of the board - the teams it has, the pieces on it, the shape of the board, etc - and can load .obj files as long as they have a .mtl file of the same name is present to use as its shape in-game. These model files can be anywhere in the [board name] folder, but I like to give them their own folder. 

b_[board name].txt can also load piece files, which are stored in "packs" like this:

 - Instructions/pieces/[pack name] (folder)

     - p_[piece name 1].txt

     - p_[piece name 2].txt

     - p_[piece name 3].txt

     - ...

     - meshes (folder)

       - [piece name 1].obj

       - [piece name 1].mtl

       - [piece name 2].obj

       - [piece name 2].mtl

       - [piece name 3].obj

       - [piece name 3].mtl

       - ...

Pieces work similarly, except they are grouped together, and loaded individually instead of by their folder.

# Writing Boards and Pieces
Boards and Pieces have behaviors saved in text files. These text files are sorted into a linear sequence of blocks started by single-character lines which each have there own unique syntax with a couple similarities:

Both Piece and Board behaviors have an opening block interpreted as the first lines of text in the file before a block indicator, which looks like this:

```
#comment like this
ingame_piecename #the first line in a text file will always be the in-game name of the piece or board
meshes/modelname #this line will point to the .obj the piece or board will use as a model

var1 0 #variables can be set to the piece or board like this
var2 2

m #this is a block indicator, which will start the block with the matching label m. The m block is where pieces determine how they create marks on the board

1 2 3 4 #vectors of numbers can be written like this, numbers with spaces between them. This line will be interpreted as an Array [1, 2, 3, 4]

?var1 > 1 ?var2 < 1 5 6 #vectors of numbers can be prefixed with conditionals like this. If a conditional fails, the rest of the line will not be interpreted

1 2 5 3 var3 6 #variables can be initialized or updated at the end of lines, these updates will execute if the line is "used." 
#The definition of using a line depends on a block. But in the case of a Piece's "m" stage the line will be used if the square highlighted on the board by the same line is clicked on by the player.

1+2 2/4 5%6 12*3 4+var1 #terms can contain algebraic expressions like these, which will not update variables involved within them
var20 #variables are parsed from strings to strings of digits before being evaluated, so this expression will have the same value as var2*10
```
Quick facts about Board and Piece files:
* Blocks are also sometimes referred to as "phases" (by Board.gd and Piece.gd) or "stages" (by Reader.gd)
* The lines are also in no particular order aside from different blocks being explicitly separate.
* Different blocks all have their own unique syntax rules designed for the behaviors they are meant to create.

Notes on Variables
* Be careful when updating variables, as the desired length of a vector of numbers changes based on the block you are in, and can create ambiguities where the user wants to update a variable at the end of a line but Mess instead reads its value as part of the vector because its not done taking input.
* Additionally, all Board Instructions after the first block indicator do not acknowledge variable updates or initializations.
* Variables are stored as floats or Strings depending on whether the interpreter can or cannot calculate a float value from the term being assigned to a variable.


