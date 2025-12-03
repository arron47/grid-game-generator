Grid Game Generator - An application by A. R. R. Reed

I am a big fan of puzzles, especially logic puzzles. Picross/nonogram is my poison of choice, but I also enjoy things like Hashi/Bridges and Sudoku.

There's a few things all of these puzzles have in common. They all operate on a grid system. They all have a fairly limited suite of available inputs. 
And, most frustratingly for me, there are exceedingly few ways to "easily" create a digitally editable version of a physical puzzle. 
At time of initial writing (late 2025), I recently came into ownership of a large collection of logic puzzle eBooks, and I have no intention of printing every page out to solve.
So, I wanted to create a method I could manually input a puzzle from the collection, save it as an editable puzzle, and solve it at my leisure. 

Up front, the scope of this application is not intended to encompass processing legal solutions for puzzles. I know of solvers for many types of puzzles I want to support, but not all, 
and I'm not interested in the idea of baking in that much logic to handle every possible combination. It could come up in the future, but don't count on it. 

Initial proof of concept will allow definition of grid size (with or without outer clues à la nonograms) of a single rectangular space, selection of a few formats of input methods, 
and saving created puzzle files locally for later reload. 

More complete intial version will include a suite of baked-in rules for various puzzle types to speed construction. 

Stretch goals include extensions of grid types or clue types; extended multi-directional grids à la "zebra puzzles"/"Einstein's puzzles", or extended clue areas à la crosswords or word/number fit puzzles.

Pie-in-the-sky, I'd love to find a way to pull in an image of a puzzle, interpret it based on a selected set of rules, and convert it to an editable format automatically. 
