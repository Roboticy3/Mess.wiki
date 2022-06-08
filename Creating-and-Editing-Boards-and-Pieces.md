# Introduction
Though I don't expect it to get very popular, Mess is ultimately going to be about user-generated content. Because of this, a lot of my work in the project has gone into not just making systems for customizing boards and pieces in Godot, but for creating my own using nothing but relocated .obj files and text documents.

The end result is a little underwhelming, the interpreter rules for writing boards and pieces never throws an error, and instead just chugs along in confusion when you do something wrong. There is currently no syntax highlighting or visual editor, so making boards or pieces takes some patience. Also, most of the features of the piece interpreter are still under development. To avoid constant wiki updates, I'm still going to write them down but just with a quick mention that they aren't in the game yet.

# Making a Board
A board is defined by a file structure

> [board name] (folder)

> > b_[board name].txt

> > pieces (folder)

> > > p_[custom piece 1].txt

> > > p_[custom piece 2].txt

> > > ...

> > meshes

> > > [board name].obj

> > > [board name].mtl

> > > [custom piece 1].obj

> > > [custom piece 1].mtl

> > > [custom piece 2].obj

> > > [custom piece 2].mtl

> > > ...