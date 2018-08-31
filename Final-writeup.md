# Project description

## Motivation

This project is interesting because it makes drawing schematic circuit diagrams possible with simple and readable syntaxes. For a long time, people especially old-schooled physics teachers, who hardly uses graphic softwares, have difficulties in drawing schematic circuit diagrams. And this somehow affects their teaching qualities. Because a DSL allows custom syntax, which can convert a programming language to a nearly natural language, it would be best for these physics teachers to use a DSL instead of graphic softwares or Microsoft Word.

## Language Domain

The domain of this language is drawing schematic circuit diagrams. This domain is useful because schematic circuit diagrams are implemented in many circumstances: physics teachers may print circuit diagrams on class notes; companies may print circuit diagrams on product user guide; engineers may use circuit diagrams when finding solutions. There are some other DSLs in this domain, for example, _circuitikz_, _SKiDL_, and _modelica_. These DSLs’ language design didn’t affect my design much because I aimed at different users. 

## Language design

The one-sentence description will be: “Programming circuit diagrams for non-computer experts”. The program mainly consists of three aspects: the “front”, the intermediate data structures and the “back”. When the programs runs, it converts the user input from the front and converts those messages into data structures, which stores the essential information from the user input. When the main function is ran, it generate outputs that are readable to Python interpreter with SchemDraw packages imported. At last, the Python interpreter will generate the final product, which is an image of the circuit. 

- Some nouns in my language are: inductors, resistors, batteries, switches, lines, voltmeters, ammeters
- Some verbs in my language are: connect, measure, add, enable
- Some adjectives in my language are: magnitude of elements, up and down, left and right, coordinates
- Some adverbs in my language are: (connect)in series, in parallel

There will be errors in my language. For example, it might cause syntax errors if the user forgets to capitalize some verbs or nouns. And it might cause other syntax errors if the user typed illegal inputs. To prevents such errors, I will use ```docstrings``` below each of my function, so that I can run doc tests to make sure the program runs correctly. Furthermore, I will use ```assert``` keyword more frequently to make sure the user know what types of error they are making. Sometimes, I will use the feature of doctests in python to find and report errors.

# Backgrounds

Perhaps the following scenario happens: my physics teacher wants to demonstrate an example circuit diagram for the whole class while he would like to draw schematic and standard circuit diagrams with his computer. Unfortunately, he is poor at using computer softwares and has little programming experiences. What should he do to address this problem? He might start thinking about domain specific languages(DSL).

To solve the physics teacher problem, one has to first figure out what are DSLs. Frankly, there are not any firm definition or boundaries for domain specific languages, but one can still identify some key elements to its definition. Computer scientist gave a he considered “valuable” definition in his book _Domain Specific Languages_, “[It is] a computer programming language of limited expressiveness focused on a particular domain”(33). From this definition, three important elements can be extracted: computer programming language, limited expressiveness and domain focus. Computer programming language means that the language itself should be both readable to human and executable to machine. Instead of building a complete software system like general purposes languages, a domain specific language should support limited features in syntactic design while express its usage clearly, leading to the definition of limited expressiveness. Lastly, a domain specific language should have a small domain focus, which makes it easier to maintain and readable and accessible to domain experts. Some good DSLs examples may be mySQL(a DSL that make queries to databases), TypeScript(a typed superset of JavaScript that compiles to plain JavaScript),  Julia(a DSL that performs numerical computing), or XML(a markup language used for encoding documents). 

The concept of domain specific languages origins from its confusion with general purposes languages(GPL). As opposed with domain specific languages, general purpose languages are computer programming languages that have various capabilities, multiple features, and far more complex than domain specific languages. They are ubiquitous in developing softwares and you might heard some of their names such as Java, C, Scala, etc. Furthermore, general purpose languages does not embrace limited expressiveness or domain focus. They contains various features like looping, inheritance, arrays, function calls, dictionaries, maps and so on. Instead of focusing on a small domain, general purpose languages are usable in almost every domains. In fact, a type of DSL, internal DSL, achieve its purpose by running a valid program inside the general purpose language.

How to implement a DSL? The first phase of making a DSL is to design a prototype, by coming out count and verbs that might be used in this domain. Before really start to write codes, the language implementor has to first consult domain experts: whether the designed language is precise yet readable to domain experts? Will domain experts be confused with some programming features?  Can the language express all the needs of domain experts? Then improve the prototype with the comments of domain experts. The next phase is to make a library or find an existing library of this domain and add fluency to it. In the case of the physics teacher, the language implementor have to find an existing library for drawing schematic circuit diagrams and find what is annoying about using the language. One common way to add fluency include method chaining, which is achieved by making each method return an object. Once fluency is added to the library, the language implementor will use various techniques to turn it into an internal DSL. When the host favor is removed, the language implementor can further translate it from an internal DSL to an external DSL.

[example]:https://github.com/Sir-Teo/project/tree/master/example%20computation

# Language Design

The DSL I made for this project is a circuit-drawing DSL. This program can be easily ran on computer: the user simply use a text editor to modify ```input.txt```(typing codes) and use the command line tool to run the python file ```parser.py``` in the code directory. In general, the input of this program is a text file with defined grammars and output a image file.

This program performs basic computations: it simply takes in the input file, convert the file into a parse tree, extract useful information from the parse tree, convert those useful information into intermediate data structures and invoke “SchemDraw” commands.

Error handling is not quite organized in this program. If the user make mistakes in the syntax( for example, putting keywords in the wrong place, using undefined circuit elements, or putting the words in the wrong order), the parser will complain about undefined tokens or unexpected inputs in the terminal. If the user make mistakes in the system( for example, connecting elements before giving them alias), the program may report other errors. There isn’t any ways to handle this kind of error, but it can be solved by using python doctests. Currently, there are not any tool support for my DSL.

The grammar of this program is rather simple: 
- Some nouns in my language are: inductors, resistors, batteries, switches, lines and alias
- Some verbs in my language are: connect, measure, add, remove, is(linking verb)
- Some adjectives in my language are: magnitude of elements, up and down
- Some adverbs in my language are: (connect)in series, in parallel

There are some other DSLs in this domain, such as  _circuitikz_, _SKiDL_, and _modelica_, but their intended users are professional electrical engineers. Therefore, I am proud to say that my DSL is unique in the entire domain.

# Example Programs
[click this link, with eight good examples][example]

# Language implementation

After a lot of thoughts, I decided to implement this project as an external DSL. The first reason is that an external DSL allows more flexible syntaxes, so the language design can be more understandable to the users. Second, considering the users of my DSL, my language design has to be as readable and approaching to natural language as possible. An internal DSL may still contains some “host favor”, which cause trouble for my users reading the writing those syntaxes. 

The programming language I used to develop this project is Python, and there’s plenty of reasons I select this programming language. First of all, I am a beginner in programming, so I will be more comfortable in python’s easy-to-learn syntax. Besides this, python language is highly extensible, I can simply import those packages if I need any third-party tool. At last, python includes features such as object oriented programming. It would be a lot easier and organized to use objects in implementing this project.

The syntax I designed for this project is simple: it is basically “ ‘connec-element-and-element-in-series/parellel” The reason I select this kind of syntax is that this sentence is closely related to our natural language, so that the user can easily understand and implement this kind of syntax. Moreover, this sentence has included useful information for the implementer to know: it tells what the elements are and what are their relationships. In this way, the implementer can turn the syntax into a output image that the user really want.

Basically, the entire program works by taking some defined syntaxes as inputs and outputs a well-drew schematic circuit diagram. The entire program can be view as a interpreter, with only inputs texts and the output image. The structure of this program is simple: it first uses a parser that turn the user inputs to a parse tree, and utilizes its built-in tree-transformer to transform the parse tree into a tree that contains useful information of the circuit. The transformed tree acts as an intermediate data structure in the entire program. With the transformed tree, the program then extract the information in the correct branches and turn them into “SchemeDraw” syntax, a python package that draws circuit diagrams. At last, the program runs the “SchemeDraw” commands and outputs a neat schematic diagram.

# Evaluation

For now, I have a working version of my circuit drawing DSL. Currently, there are four main syntaxes in the language: ```connect```(components), ```add```(components), ```enable```(modes) and declaring components. While Each individual program must have a ```connect``` statement, telling what kinds of circuit should the user draw; there can be multiple ```add``` statements, making the program being able to draw a variety of circuits. 

There are quite many portions of this program that works well. For example, one can add different element to a desired position several times, both in series and in parallel. By this one simple statement, the user can create really complicated circuits quickly and effectively. Another other shining feature is enabling modes. For now, there are only two modes, ```hand-mode``` and ```draw-mode```. When ```hand-mode``` is enabled, the program outputs a circuit that looks as if it was draw by hands. When ```draw-mode``` is enabled, the user can literally draw any types of circuit he or she want by adding attributes. 

Still, there are some parts of programs that troubled me, even though my host language is Python, which is highly scalable and supports multiple features. First, if the user add to many statements, the program will sometimes draw fragmented circuits. And the syntax design is really strict so that the user has to be really careful in the components declaration in order not to make mistakes. Another part that troubled me is error handling. It is really difficult in implementation that identify which kinds of error the user is producing: whether it is mistyping, spacing or inserting special characters. Last but not least, the program is quite difficult to maintain: whenever I add a new feature into the program, I have to modify codes in many modules, which is quite time consuming and error-prone. There are some parts of my architecture were designed poorly.

Up to now, I think my program is quite easy to use, but in the users’ perspectives, it tells a different story. Since my intended users are people that seldom use computers, it is reasonable to assume that they have little knowledge in using terminals. It might be somehow difficult for them to open up a terminal, navigates to the program repository, use a text editor like vim to modify the inputs, and type in the command to run the entire program. In order to greatly improve the users’ experience, I am deciding to develop a graphical user interface for my program, so that the user can accomplish the above steps in a single window. Moreover, I want to simplify my syntax so that it supports ambiguity. The program will somehow imply the users’ intentions. To further improve my project, I have distributed my program to several of my classmates and ask them for user experiences. And this method works well for me. Some users have said that the previous syntax(```connect COMPONENT and COMPONENT in CONNECTION_TYPE```) was too implicit and unable to connect two elements that shares the same name. So I made a new kind of syntax for component declaration in respond to my classmate’s comment.

There are still plenty left in my implementation of this circuit drawing DSL. First, as I said in the above paragraph, I would like to develop a simple GUI that improves user experience. Next I am going to design a brand new syntax for logic gates, so that the user can draw more types of circuits. Last but not least, I want to make a ```calculator``` mode that immediately calculates different data in the circuit such as current, voltage, and resistance.


