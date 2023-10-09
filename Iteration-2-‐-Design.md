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
* Set up: devices connect given boards and open IDE program, open the code, and transfer onto the board.
* Interact: users will be able to press a board switch to send a message of a particular ID onto the bus. Observe how the LEDs on the board acts.
* Debug: If the switches and LEDs do not interact as intended review the code and repeat the steps.

# Sequence Diagrams: 
![Iteration 2 seq](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%202/seq.png?raw=true)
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

# UML Class diagram(s):

![UML_Class_Diagram drawio](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/4701640d-686d-40ff-bfb6-b8549fb82a40)


# Initial code (Bryan/Andrew/Yeongwoong):
The initial code can be found in the *[First_Prototype.c](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/First_Prototype.c)* folder. This code is not functional or testable at the time of creation due to not yet possessing a CAN analyzer which is required for the code to function properly. This code is more of a concept for what the Curiosity board's code will look like in the future.

# Project Timeline:
![RoadMap timeline](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/3e4034a4-bb99-4a9e-9e02-a6c19c00471e)
[Link to the RoadMap Timeline](https://github.com/users/LightTheBlues/projects/9/views/2)

TimeLine also available on google sheet : [link](https://docs.google.com/spreadsheets/d/1Dk7XfM3eOMDzKiJNXWAC6XzPDCDBuHPmGRXASO7O8GA/edit#gid=0)


***