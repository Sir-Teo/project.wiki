# Project description

## Motivation

This project is interesting because it makes drawing schematic circuit diagrams possible with simple and readable syntaxes. For a long time, people especially old-schooled physics teachers, who hardly uses graphic softwares, have difficulties in drawing schematic circuit diagrams. And this somehow affects their teaching qualities. Because a DSL allows custom syntax, which can convert a programming language to a nearly natural language, it would be best for these physics teachers to use a DSL instead of graphic softwares.

## Language Domain

The domain of this language is drawing schematic electrical circuit diagrams. This domain is useful because schematic circuit diagrams are implemented in many circumstances: physics teachers may print circuit diagrams on class notes; companies may print circuit diagrams on product user guide; engineers may use circuit diagrams when finding solutions. There are some other DSLs in this domain, for example, _circuitikz_, _SKiDL_, and _modelica_. These DSLs’ language design didn’t affect my design much because we aimed at different users. 

## Language design

The one-sentence description will be: “Programming circuit diagrams for non-computer experts”. The program mainly consists of three aspects: the “front”, the intermediate data structures and the “back”. When the programs runs, it converts the user input from the front and converts those messages into data structures, which stores the essential information from the user input. When the main function is ran, it generate outputs that are readable to Python interpreter with SchemDraw packages imported. At last, the Python interpreter will generate the final product, which is an image of the circuit. 

- Some nouns in my language are: inductors, resistors, batteries, switches, lines
- Some verbs in my language are: connect, measure, add, remove
- Some adjectives in my language are: magnitude of elements, up and down
- Some adverbs in my language are: (connect)in series, in parallel

There will be errors in my language. For example, it might cause syntax errors if the user forgets to capitalize some verbs or nouns. And it might cause other syntax errors if the user typed illegal inputs. To prevents such errors, I will use ```docstrings``` below each of my function, so that I can run doc tests to make sure the program runs correctly. Furthermore, I will use ```assert``` keyword more frequently to make sure the user know what types of error they are making.