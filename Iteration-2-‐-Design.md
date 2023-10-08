# Refined Requirement Document (Everyone)
Start with your requirements document (copy it over). Update it based on the feedback received from your requirements document, and include the explicit new refinements listed below as well.

Your document needs to include all of the following components.

# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)

# Team Info: 

Team name: μdip [micro-dip]

Team members :

- Andrew DiFranco
- Bryan Marquez
- SeungJun Ryu
- Yeongwoong Choi
- Zhi Yong Li


# Vision Statement: 
The main purpose of this project is to gain a basic understanding of control area network (CAN) protocols and embedded programming via implementation onto dsPIC33CK1024MP710 Family microcontrollers. With hands-on experimentation and observation of the dsPIC33EV 5V CAN-LIN STARTER KIT capabilities, preparation and eventual implementation for CAN protocol onto the dsPIC33C Touch-CAN-LIN curiosity development board can be made. 

If implementation of CAN onto the dsPIC33C Touch-CAN-LIN curiosity development board is successful, then a competent understanding of CAN communication, embedded programming and trouble shooting, and microcontrollers should be achieved. 

Although the main goal is to implement CAN communication onto the dsPIC33C Touch-CAN-LIN curiosity development board, additional features could be explored if time permits such as implementation of more advanced communication protocols like CAN-FD.

# Feature List: 
* End-of-project deliverables:
     * Presentation to demonstrate CAN communication on the Touch-CAN-LIN curiosity development board
     * Analysis document
     * Design document
     * Installation instructions
     * User manual
* Implementation:
     * Run demonstration on the dsPIC33EV 5V CAN-LIN STARTER KIT
     * CAN-FD protocols on curiosity
     * CAN 2.0 protocols on curiosity
     * Masking and filtering of message IDs
     * Sending and receiving capabilities for various message types between curiosity and starter boards
     * Collision detection and handling of arbitration 
* Possible project expansions:
     * Can analyzer 
     * Connection between boards to simulate a CAN bus network
     * Graphical user interface that shows active registers (represented by 4 LED’s)

# UML Use Case Diagram: 
*Improved use case model from the previous iterations.*
![Iteration 2 UML Diagram](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/29f4fe31-ee2c-420f-b972-1e2011ec560d)

# Key use-cases: 
*Improved list of key use cases from the previous iteration.*

# Sequence Diagrams: 
*Key use-cases explained as sequence diagrams (a few of them) to identify key components of the system.*

# Architecture: 
Package Diagram of major subsystems within our software:

![Architecture drawio](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/3193d1d7-3a6e-4a07-9698-968e080a9389)

All code will be developed within the MPLAB IDE X. An older version of the compiler is necessary (v1.7 or earlier) is required to compile code written in the IDE and transfer it to the board. MCC Melody will automatically import any of these header files in to Main.C when necessary:

* <assert.h>; diagnostics
* <ctype.h>; char handling
* <errno.h>; errors
* <float.h>; floating-point characteristics
* <limits.h>; implementation-defined limits
* <locale.h>; localization
* <setjmp.h>; non-local jumps
* <signal.h>; signal handling
* <stdarg.h>; variable argument lists
* <stddef.h>; common definitions
* <stdio.h>; input and output
* <stdlib.h>; utility functions
* <string.h>; string functions
* <time.h>; date and time functions
* <math.h>; mathematical functions



*Include an architecture overview diagram (UML subsystem diagram) and its explanation, so we can see you have a basic understanding of the components and how they will interact.
Include a picture of how your stack will appear in deployment if it is not standard.
Discuss which architectural design pattern(s) you are following in your design (if any, among MVC, layered, client-server, repository, pipe-filter, etc.).
List all proposed frameworks and libraries you plan to use including web server, database, helper libraries such as JSON helper libraries, Google maps, Facebook API, etc.*

# UML Class diagram(s):

![UML_Class_Diagram drawio](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/4701640d-686d-40ff-bfb6-b8549fb82a40)


# Initial code (Bryan/Andrew/Yeongwoong):

**I think that we are probably just going to need to imitate the main function but cater it towards CAN. We can't  really write or test code until we get the boards**

*All members of the group need to be able to have the dev stack stood up on their own development platform.
Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.*

# Project Timeline(Leo/ Jun):
*Make sure you have project backlog created in the Projects tab of your GitHub projects repo. Assign tasks to your team members.
Make a project timeline chart (using google sheets) to show your project's planning of activities, dependencies, and task assignments. Add a snapshot of it here. Make sure that all task deadlines finish by the end of the semester before project presentation.
Include the current snapshot of your project timeline here and also provide a link to your project time (Google Sheets?)*

[Submission](https://github.com/edogdu/software-engineering-course/wiki/Iteration-2:-Design#submission)
In the Wiki pages of the repo, create a page named “Iteration 2 - Design”. Submit all requirements (above) in this page.
Wiki text should be formatted using markdown. See: [Adam's Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a few tips. Or https://github.com/tchapi/markdown-cheatsheet/blob/master/README.md.
You will need to make a well-organized and readable wiki.
Use [draw.io](http://draw.io/) to draw UML Use Case Model and UML Class Diagrams, as well as Architecture.
Print the wiki page as PDF and upload to BB.
[Reading](https://github.com/edogdu/software-engineering-course/wiki/Iteration-2:-Design#reading)
[UML Class Diagram Tutorial](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/)
[UML Class Diagram by Ambler](http://agilemodeling.com/artifacts/classDiagram.htm)
[UML Use Case Diagram by Ambler](http://www.agilemodeling.com/artifacts/useCaseDiagram.htm)
[JHU lecture notes on requirements capture phase](http://pl.cs.jhu.edu/oose/lectures/requirements.shtml)
[UI/UX Sketching Techniques](https://uxdesign.cc/ui-ux-sketching-techniques-101-7e91d854ae3d)
[Guide to UI/UX Tools 2020](https://www.karimmuhtar.com/the-definitive-guide-to-different-ux-design-tools-in-2020/)
[Design Patterns Tutorial from SourceMaking](https://sourcemaking.com/design_patterns)
(Adapted from http://pl.cs.jhu.edu/oose/index.shtml)