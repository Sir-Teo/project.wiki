# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critique you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the
design, implementation, or evaluation as a result?

Last week's critique was quite good. Harry made some impressive comments on my projects. His comments are quite the same as I was thinking: adding more features to the language, consulting domain experts for advice in designing the language. But there is one point I don't agree with the critique, which is making the syntax like this 
```
set_label capacitor tyler 20000 C
```
I don't fully agree with this modification because it makes the code a bit harder to understand for the user, since my users are those who are not good at computer science.

I agree with other comments Harry made. And I will make my modification with those comments. I will change some of my implementation in entering the unit.

## Description

**TODO:** Fill in this part with a description of the work you did this week:
tasks you did, important design decisions you made, changes to previous
decisions, questions that you discovered while working, a feature you finished,
etc. Include images (e.g., a sketch of the design or a screenshot of a running
program), links to code in your GitHub repo, and any other resources that you
think will help clearly convey your design process.

Basically what I have done this week is preparing for my implementation of a new feature, connecting elements in parellel.

As I was working on my implementation, I realized that I cannot extract the right information from the parse tree, even though the program is working fine. So I reorgranized the file ```TreeTransformer.py``` and improved the way iterating through the parse tree.

Now, I am working on the new feature, and hopefully it will be done by next week.

## Questions for you to answer

**What is the most important issue for your project? For example, what design decision do
you need to make, or what implementation issue are you trying to solve?**

Currently, the most important issue for my project is: How can I make connecting in parellel possible? This is the most important issue I am trying to solve now. And what other features should I add to this project? 

**What questions do you have for your critique partner? What feedback can they
give you that would help you the most?**

What other features do you wish to add in this project?  How do you describe the example circuit in my ```README``` file?

**How much time did you spend on the project this week?**

4 to 4.5 hous of hard work