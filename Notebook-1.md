# Design notebook entry

## Description

**TODO:** Fill in this part with a description of the work you did this week:
tasks you did, important design decisions you made, changes to previous
decisions, questions that you discovered while working, a feature you finished,
etc. Include images (e.g., a sketch of the design or a screenshot of a running
program), links to code in your GitHub repo, and any other resources that you
think will help clearly convey your design process.

I did quite a lot of work in this week. Before this week, my program still cannot successfully ran on my computer. All I have is a parser and a parse tree of my grammars.

I fist re-designed my grammars, adding a feature of aliasing elements. In this way, the user can better know which element to connect with and setting the label of elements.

Next, I finished implementing the tree transformer, so that it successfully transforms a parse tree into a data structure that contains useful information for the circuit. During this process, I added ```__repr__``` and ```__str__``` to both my ```line``` class and ```element``` class for better debugging

In the end, I implemented a ```process_tree``` method to further convert those information to a intermediate representation of the circuit, using the “middle” parts I created before. The program successfully outputted the desire image I want.

There is one problem I discovered as I working through the codes. The aliasing mechanism isn’t really functioning well. If I change the order of the alias, the output marks no difference. The next thing I am going to do is probably fix this problem and add a new feature to my DSL, which is connecting lines in parallel.


## Questions for you to answer

**What is the most important issue for your project? For example, what design decision do
you need to make, or what implementation issue are you trying to solve?**

The most important issue for my project is that I didn’t make use of the parse tree. I need to learn some techniques to iterate through trees and a more efficient way to extract information from trees. So the next big problem I am going to solve is fixing my codes in ```parser.py```

**What questions do you have for your critique partner? What feedback can they
give you that would help you the most?**

I don’t think my grammar is efficient in describing circuits. Could you give me some advice on designing the grammar?

**How much time did you spend on the project this week?**


Approximately 5 hours implementing and 3 hours writing
