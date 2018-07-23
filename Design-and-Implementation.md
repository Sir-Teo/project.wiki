[example]:https://github.com/Sir-Teo/project/tree/master/example%20computation
# Language design and implementation overview

## Language design

The DSL I made for this project is a circuit-drawing DSL. This program can be easily ran on computer: the user simply use a text editor to modify ```input.txt```(typing codes) and use the command line tool to run the python file ```parser.py``` in the code directory. In general, the input of this program is a text file with defined grammars and output a image file.

This program performs basic computations: it simply takes in the input file, convert the file into a parse tree, extract useful information from the parse tree, convert those useful information into intermediate data structures and invoke “SchemDraw” commands.

Error handling is not quite organized in this program. If the user make mistakes in the syntax( for example, putting keywords in the wrong place, using undefined circuit elements, or putting the words in the wrong order), the parser will complain about undefined tokens or unexpected inputs in the terminal. If the user make mistakes in the system( for example, connecting elements before giving them alias), the program may report other errors. There isn’t any ways to handle this kind of error, but it can be solved by using python doctests. Currently, there are not any tool support for my DSL.

The grammar of this program is rather simple: 
- Some nouns in my language are: inductors, resistors, batteries, switches, lines and alias
- Some verbs in my language are: connect, measure, add, remove, is(linking verb)
- Some adjectives in my language are: magnitude of elements, up and down
- Some adverbs in my language are: (connect)in series, in parallel

There are some other DSLs in this domain, such as  _circuitikz_, _SKiDL_, and _modelica_, but their intended users are professional electrical engineers. Therefore, I am proud to say that my DSL is unique in the entire domain.

## Example computations
[click this link][example]

## Language implementation

After a lot of thoughts, I decided to implement this project as an external DSL. The first reason is that an external DSL allows more flexible syntaxes, so the language design can be more understandable to the users. Second, considering the users of my DSL, my language design has to be as readable and approaching to natural language as possible. An internal DSL may still contains some “host favor”, which cause trouble for my users reading the writing those syntaxes. 

The programming language I used to develop this project is Python, and there’s plenty of reasons I select this programming language. First of all, I am a beginner in programming, so I will be more comfortable in python’s easy-to-learn syntax. Besides this, python language is highly extensible, I can simply import those packages if I need any third-party tool. At last, python includes features such as object oriented programming. It would be a lot easier and organized to use objects in implementing this project.

The syntax I designed for this project is simple: it is basically “ ‘connec-element-and-element-in-series/parellel” The reason I select this kind of syntax is that this sentence is closely related to our natural language, so that the user can easily understand and implement this kind of syntax. Moreover, this sentence has included useful information for the implementer to know: it tells what the elements are and what are their relationships. In this way, the implementer can turn the syntax into a output image that the user really want.

Basically, the entire program works by taking some defined syntaxes as inputs and outputs a well-drew schematic circuit diagram. The entire program can be view as a interpreter, with only inputs texts and the output image. The structure of this program is simple: it first uses a parser that turn the user inputs to a parse tree, and utilizes its built-in tree-transformer to transform the parse tree into a tree that contains useful information of the circuit. The transformed tree acts as an intermediate data structure in the entire program. With the transformed tree, the program then extract the information in the correct branches and turn them into “SchemeDraw” syntax, a python package that draws circuit diagrams. At last, the program runs the “SchemeDraw” commands and outputs a neat schematic diagram.