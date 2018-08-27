# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critique you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

Harry's comments are quite useful and gives guidance to what I am going to implement finally. However, I didn't followed exactly what he said, but made some modifications. Since a not-closed circuit is more difficult to describe, I made some new syntaxes as well as some new features to make the goal possible.

## Description

**TODO:** Fill in this part with a description of the work you did this week:
tasks you did, important design decisions you made, changes to previous
decisions, questions that you discovered while working, a feature you finished,
etc. Include images (e.g., a sketch of the design or a screenshot of a running
program), links to code in your GitHub repo, and any other resources that you
think will help clearly convey your design process.

I have made some big progresses this week.

After the end of last week, I am wondering what else I can implement besides connecting and adding elements. So I reread the library document of ```SchemDraw``` and see what other things I can add to my project.

I designed a new grammar called ```enable``` , which enables a mode. There are currently 3 modes functioning well in my program, the ```hand-mode``` and ```draw-mode```.

When the hand-mode is enabled, the output circuit will looks like if it was drew by hand. This feature is easy to materialize, simply calling a predefined function in the ```SchemDraw``` Library.

When ```draw-mode``` is enabled, instead of drawing a closed circuit with descriptive statements, it makes a circuit step by step, follows the grammar of ```add COMPONENT with ATTRIBUTES``` To accomplish this feature, I rewrote the ```parser``` function and wrote a subclass of the ```Element``` class, which overrides the ```Element``` class when the mode is enabled. With this new feature, I can literally make any circuit I want.

## Questions for you to answer

**What is the most important issue for your project? For example, what design decision do
you need to make, or what implementation issue are you trying to solve?**

For now, I find a bug in my implementation of ```draw-mode```. It cannot draw to same components with the same name. The reason for this is because I used dictionary in storing the informations, and dictionaries do not allow two keys that shares the same name.

**What questions do you have for your critique partner? What feedback can they
give you that would help you the most?**

If you are a physics student, what is one more thing that you would like to include in my project besides those I have implemented?

**How much time did you spend on the project this week?**

I spent more than 7 hours writing and deleting my codes.