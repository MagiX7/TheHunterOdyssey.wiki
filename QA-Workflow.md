# QA Workflow
In this page we will explain the different steps we will follow in order to fix a bug.
We will be explaining the tools for reporting bugs, methods, all production stages workflow, software to be used, milestone delivery protocol, QA process and bug properties to ensure that the final result is a high-quality product with a solid code.

# Index
- [Pre-production](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#pre-production-concept-discovery)
- [Production](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#production-vertical-slice--alpha)
- [Post-production](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#post-production-gold)
- [Tools used](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#tools-used)
- [Milestones](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#milestones)
- [QA Process](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#qa-process)


## Concept Discovery

In the pre-production stage we made the videogame's documentation before starting coding. We had a good idea and started to plan it, polished it and prepared a pitch to convince the investors.

The code was also adapted to the new tools we will be using, letting it ready for the production stage.

### Workflow
- **Two** meetings per week.
-  Lead revises the tasks done so far.

## Vertical Slice & Alpha

The game production will start on **Monday, 15th March** just after the Concept Discovery delivery. Here we will begin to code and start making the game itself.

Each Friday we will be doing a team meet up to see how everyone is doing with his tasks, and help those who need it.
After every meet up, we will be testing a build to see if some bugs appeared.

### Workflow
- **Weekly meet up** in order to see how others are going so far.
- **Weekly build test** to ensure a high-quality final product.
- **Emergency meet up** if a member is hard stuck with a task.


## Gold
At this point, we mainly will focus in polishing and fixing bugs, but also implementing items usage or controller support, among other stuff.
Also we will prepare the trailer for the game.

### Workflow
- **Weekly meet up** to see how each member is doing with his tasks.
- **Daily releases** and test.

## Tools used

### Bugs report
In order to report bugs, we will be using Github Issues. To create a new issue, press the green button to the right named "New Issue", add a title, and describe the bug as concrete as possible following the provided template. Also you can put a label to the issue in order to give more information to the team.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/QA%20Workflow/qa_issue.png)

The template can be found [here.](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/bug_report_template.md) 

### Performance analysis
To see how optimal our project is, we will be using Optick (a.k.a Brofiler).

Optick is a super-lightweight C++ profiler for Games.
It provides access for all the necessary tools required for efficient performance analysis and optimization:
instrumentation, switch-contexts, sampling, GPU counters.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_020.png)

## Milestones
### External milestones

A week before the delivery, the team will specially focus into solving bugs. The QA master will test the game with all the team watching him. After that, if some bugs appeared, we will have a week to fix them.

Before the delivery, one or two days, the game will be tested again in order to ensure all the bugs were solved.

* **Vertical Slice** deliver: **18th April**
    - The first QA test will be done in **12nd April**. Second one will be done in **16th April**.

* **Alpha** deliver: **16th May**
    - The first QA test will be done in **10th May**. Second one will be done in **14th May**.

* **Gold** deliver: **3rd June**
    - The first QA test will be done in **27th May**. Second one will be done in **1st June**.

### Internal milestones

After the weekly meet up on Fridays, we will test a build that was made the day before, in order to detect and fix bugs.
This session will mainly consist in a game test by the QA with all the team reunited.

## QA Process

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/QA%20Workflow/qa_process.png)

[Return to index](https://github.com/MagiX7/Project-II/wiki/QA-Workflow#index)

[Return Home](https://github.com/MagiX7/Project-II/wiki)