# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critique you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

Harry gave me some useful information about how to describe circuits involving logic gates, which is going to be the next feature I am going to implement. However, I don't think the combining function in Scala is also useful in Python, which is the language I am using. 

I don't really agree with the grammar he suggested about logic gate, because the style and formatting of his grammar does not match my intended users of this program. But his suggestions inspired me for the new grammar.

## Description

**TODO:** Fill in this part with a description of the work you did this week:
tasks you did, important design decisions you made, changes to previous
decisions, questions that you discovered while working, a feature you finished,
etc. Include images (e.g., a sketch of the design or a screenshot of a running
program), links to code in your GitHub repo, and any other resources that you
think will help clearly convey your design process.

I did many things this week.

First, I finished my second feature, connecting two elements in parallel. Then I found that the two features I implemented are not compatible with each other, meaning that I can't have two features working at the same time. So I reorganized the parse tree, and changed the path of the stored ```names```.

Then I started implementing my next feature, that is, adding new elements in parallel or in series. The back end implementation of this new feature is successful, I am able to draw parallel circuits iteratively. But there are some mistakes in the parsing process, and I can't get that fixed.

## Questions for you to answer

**What is the most important issue for your project? For example, what design decision do
you need to make, or what implementation issue are you trying to solve?**

I have some difficulty in extracting information from the transformed parse tree. I feel that I violated the abstraction barrier.

**What questions do you have for your critique partner? What feedback can they
give you that would help you the most?**

What other features can I add to this program, besides the ones that I mentioned before?

**How much time did you spend on the project this week?**

More than 6 hours of coding