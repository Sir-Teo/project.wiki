[example]:https://github.com/Sir-Teo/project/tree/master/example%20computation
# Language design and implementation overview

## Language design

The DSL I made for this project is a circuit-drawing DSL. This program can be easily ran on computer: the user simply use a text editor to modify ```input.txt```(typing codes) and use the command line tool to run the python file ```parser.py``` in the code directory.

Basically, the entire program works by taking some defined syntaxes as inputs and outputs a well-drew schematic circuit diagram. The structure of this program is simple: it first uses a parser that turn the user inputs to a parse tree, and utilizes its built-in tree-transformer to transform the parse tree into a tree that contains useful information of the circuit. The transformed tree acts as an intermediate data structure in the entire program. With the transformed tree, the program then extract the information in the correct branches and turn them into “SchemeDraw” syntax, a python package that draws circuit diagrams. At last, the program runs the “SchemeDraw” commands and outputs a neat schematic diagram.

Error handling is not quite organized in this program. If the user make mistakes in the syntax( for example, putting keywords in the wrong place, using undefined circuit elements, or putting the words in the wrong order), the parser will complain about undefined tokens or unexpected inputs in the terminal. If the user make mistakes in the system( for example, connecting elements before giving them alias), the program may report other errors. There isn’t any ways to handle this kind of error, but it can be solved by using python doctests. Currently, there are not any tool support for my DSL.

The grammar of this program is rather simple: 
- Some nouns in my language are: inductors, resistors, batteries, switches, lines and alias
- Some verbs in my language are: connect, measure, add, remove, is(linking verb)
- Some adjectives in my language are: magnitude of elements, up and down
- Some adverbs in my language are: (connect)in series, in parallel


## Example computations
[click this link][example]

## Language implementation