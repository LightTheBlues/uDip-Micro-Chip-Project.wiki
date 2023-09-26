In this iteration you need to give the requirements your project should meet, and an outline of the planned architecture.

Your team's submission should include the following.

# Project/Product Title
##  Team Info: (Yeongwoong)
-----
### Team name: μdip [micro-dip]
------
### Team members
- Andrew DiFranco
- Bryan Marquez
- SeungJun Ryu
- Yeongwoong Choi
- Zhi Yong Li

## Vision Statement: (Yeongwoong)
This project is aimed at implementing advanced programs, which are for the dsPIC33CK256MP508 - Digital Signal Processor and meet the requisites of Microchip.

The main purposes are to learn fundamental skills for understanding the microcontroller and its protocol, to acquire principles of embedded system, and to rectify the codes which can result in misbehavior.

As goals which are given by Microchip can vary according to progress on the project, implementing codes related with CAN protocol on the microcontroller and testing it are crucial and initial goals.

## Feature List: (Bryan)
*List the features of final product. If the project/product is in an area that is something not common knowledge, include a Domain # # Analysis along with your features -- [Some details here](http://pl.cs.jhu.edu/oose/lectures/requirements.shtml#domain-modeling).*

* Showcase the message transmission and reception capabilities of the sPIC33C Digital Signal Controller.
* Demonstrate functional message filtering and masking so that messages are accepted and rejected based on their ID.
* Accurate timing configuration to ensure synchronized bus communication.
* Included simulations to demonstrate CAN functionality to send and receive messages with different IDs and data, handle collisions, and handle message errors.

## UML Use Case Diagram: (Leo)
Draw your system's use case model and include here.
* [Draw.io Tool](https://app.diagrams.net/)
* [Example](http://agilemodeling.com/artifacts/useCaseDiagram.htm)

## UI Sketches: (Jun) //Ask if we need UI
(aka storyboards/mocks) Key UI elements to help express your vision. If it is a phone app you are encouraged to use one of the many nice storyboarding tools for this. Focus on the non-trivial aspects of the app, not the obvious features such as login or change password.
Key use-cases You don't need to write a long list of use-cases; instead we want use-cases only for complex multi-step processes which are not obvious from the UI sketches. For example, "login" in most applications is a self-explanatory process so you do not need to make a use-case for it. Also if your storyboards/mocks clearly show the stepwise sequence there is no need to repeat that information in a use-case. If you don't have any key use-cases it is a sign your project is too data-centric: it has no interesting algorithms in it.
* [Draw.io Tool](https://app.diagrams.net/)
* [Example](https://uxdesign.cc/ui-ux-sketching-techniques-101-7e91d854ae3d)

## Architecture: (Andrew)
Describe the major packages, components, and your proposed deployment methodology. Include a listing of Frameworks, libraries, tools, etc. you plan to use.
The project centers around creating executables specifically for the dsPIC33CK256MP508 Digital Signal Controller. Special considerations must be made to account for the computationally low performance of the DSC.
### DSC specs:
* 256 KBytes Flash
* 24 KBytes Data SRAM
* 16x 16 bit registers
Firmware will be written to the DSC via a USB input on the dsPIC33C Touch-CAN-LIN Curiosity Development board. All code will be in C or assembly using MPLAB X Integrated Development Environment to create new functions and MPLAB XC Compiler to “bake” these commands into the DSC. We will be using a variety of Microchip Libraries that deal with facilitating CAN 2.0 communication between any broadcasting node within the network.
### Implementation:
CAN 2.0 protocol was chosen over the newer CAN-FD because the dsPIC33EV LIN-CAN starter kit we will be learning from can only recognize 2.0 procedure, allowing us the option to connect both the curiosity development board and the starter kit if we so choose. Hence, Standard (11 bit) and Extended (29 bit) CAN frames will be the only protocols employed when sending/ receiving data.
### General CAN 2.0 Frame Format
![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/CAN-Frame_mit_Pegeln_mit_Stuffbits.svg/2880px-CAN-Frame_mit_Pegeln_mit_Stuffbits.svg.png)


While no code is required for this submission, you should be downloading and installing various frameworks you have not used before, reading the documentation on how to use those frameworks, installing, running, and playing with provided demo examples, etc. You are also encouraged to develop one-off prototypes if you need to check feasibility of a design idea.
If your project is a variation on an existing application, mention somewhere the application and describe how you plan to make your project different.
Make sure you have been thorough in your requirements. Some common incompletenesses include:

Your overview is incredibly vague and lacks concrete features or requirements that show you put some real time into thinking about your design.
Features apparent from the vision statement and UI sketches are missing from the feature list, or key features are not appearing in any UI sketch.
An important sequence of actions is not made clear in either UI sketches or a use-case.