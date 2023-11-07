A final update on the design:

The results of the system design process are recorded in the System Design Document (SDD). This document completely describes the system at the architecture level, including subsystems and their services, hardware mapping, data management, access control, global software control structure, and boundary conditions. The SDD should define a virtual machine that implements all requirements in the RAD, and it should provide a foundational guide for further implementation details all the way to an executable solution.

Note that the SDD is a "live" document that should be incrementally expanded and refined during review cycles.

Audience

The audience for the SDD includes the software architect and lead members (liaisons) from each subsystem development team.

[To do:](https://github.com/edogdu/software-engineering-course/wiki/Iteration-5:-Final-Design#to-do)
Complete Software Design Ddocument (SDD) (below) in regard to comments from the previous iteration, and submit a PDF copy to Blackboard,
Continue implementation,
Actively use GitHub for (a) source code development, (b) project management, (c) issue resolution. These will be graded according to individual team members' activity and participation.
Update wiki pages for requirement and design changes during development.
Make sure that your design and implementation are synced.
[System Design Document (SDD)](https://github.com/edogdu/software-engineering-course/wiki/Iteration-5:-Final-Design#system-design-document-sdd)
Introduction
Purpose of the system
Design goals
Definitions, acronyms, and abbreviations
References
Overview
Current software architecture
Explain the existing system (if there is no existing system, you are designing a new system, then skip this part).
Proposed software architecture
Overview
Subsystem decomposition
A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.
Hardware/software mapping
A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
Persistent data management
A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
Access control and security
Access matrix, which users access which parts of the software.
Global software control
Describe how the global software control is implemented. In particular, this section should describe how requests are initiated and how subsystems synchronize. This section should list and address synchronization and concurrency issues.
Boundary conditions
List and describe the boundary conditions: startup, shutdown, and error behavior of the system.
Subsystem services
[UML Class Diagram](https://sparxsystems.com/resources/tutorials/uml2/class-diagram.html) for each subsystem in 3.ii
Implementation
List the code structure (GitHub subfolders) here with brief description of each subfolder, and main responsible developers for each.
Glossary
Appendix. Project Plan

Project tasks (product backlog) and time needed to implement with a deadline. Include a snapshot view of the roadmap from project timeline.
Reference.

[SDD explanations](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html).