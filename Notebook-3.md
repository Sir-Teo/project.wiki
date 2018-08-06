# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critique you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

Harry actually gave me some usefully advice, and I will follow what he told me to do. In fact, I am thinking the same thing as Harry in his comments: after finishing this new feature, I will try to mix the two existing feature together! Moreover, Harry pointed out that there were some mistakes in my readme file. I will fix that immediately.

## Description

**TODO:** Fill in this part with a description of the work you did this week:
tasks you did, important design decisions you made, changes to previous
decisions, questions that you discovered while working, a feature you finished,
etc. Include images (e.g., a sketch of the design or a screenshot of a running
program), links to code in your GitHub repo, and any other resources that you
think will help clearly convey your design process.

## Questions for you to answer

**What is the most important issue for your project? For example, what design decision do
you need to make, or what implementation issue are you trying to solve?**

This week, I am implementing the new feature, connecting elements in parallel. There is a main difficulty in the implementation: in order to connect two ```lines``` in parallel, their length must be equal. That is, the elements they contain must be the same. With this being said, I have to make sure that the extra space in one line is filled with ```line``` elements. And this is where I have difficulty. 

Currently, this new feature is still unable to accomplish. And I am working hard to find out a way to solve this problem.

Besides, I am facing some other difficulty in implementing the "back". Since the ```SchemeDraw``` library itself draws elements in order, it is quite difficult to draw a close loop with two elements connected in parallel. And it is more difficult to replicate this process, so that more elements can be connected in parallel following the same ```SchemeDraw``` code. I am currently looking for a way to draw circuits repeatedly.

**What questions do you have for your critique partner? What feedback can they
give you that would help you the most?**

How would you describe circuits with logic gates?

**How much time did you spend on the project this week?**

2.5 hours of coding and 2 hours of testing out ```SchemeDraw``` library