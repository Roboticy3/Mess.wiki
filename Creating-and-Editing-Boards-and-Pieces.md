# Introduction
Though I don't expect it to get very popular, Mess is ultimately going to be about user-generated content. Because of this, a lot of my work in the project has gone into not just making systems for customizing boards and pieces in Godot, but for creating my own using nothing but relocated .obj files and text documents.

The end result is a little underwhelming, the interpreter rules for writing boards and pieces never throws an error, and instead just chugs along in confusion when you do something wrong. There is currently no syntax highlighting or visual editor, so making boards or pieces takes some patience. Also, most of the features of the piece interpreter are still under development. To avoid constant wiki updates, I'm still going to write them down but just with a quick mention that they aren't in the game yet.

# Setting up Boards and Pieces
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

m #this is a block indicator, which will start the block with the matching label m. 
#The m block is where pieces determine how they create marks on the board

1 2 3 4 #vectors of numbers can be written like this, numbers with spaces between them. 
#This line will be interpreted as an Array [1, 2, 3, 4]

?var1 > 1 ?var2 < 1 5 6 #vectors of numbers can be prefixed with conditionals like this. 
#If a conditional fails, the rest of the line will not be interpreted
#Conditionals can also "interrupt" lines like this:
1 2 ?var1 < 2 3 4
#This will interperet as 1 1, or as 1 1 3 4 depending on the result of the conditional

1+2 2/4 5%6 12*3 4+var1 #terms can contain algebraic expressions like these, which will not update variables involved within them

var20 #variables are parsed from strings to strings of digits before being evaluated.
#Therefore, the above expression will have the value of var2 with an added 0 and the end.
#If var20 were a variable, the value of var20 would be used instead.
```
Quick facts about Board and Piece files:
* Blocks are also sometimes referred to as "phases" (by Board.gd and Piece.gd) or "stages" (by Reader.gd)
* The lines are also in no particular order aside from different blocks being explicitly separate.
* Different blocks all have their own unique syntax rules designed for the behaviors they are meant to create.

Notes on Variables
* All Board Instructions after the first block indicator do not acknowledge variable updates or initializations, but can still read them.
* Variables are stored as floats or Strings depending on whether the interpreter can or cannot calculate a float value from the term being assigned to a variable.
* Strings with spaces will always be stored as multiple strings separated by the spaces between them.
* If a variable with a string value is referring to a file, the path will be relative to the board or piece's containing folder. The path can be made relative to the location of the game by prefixing it with "@".


