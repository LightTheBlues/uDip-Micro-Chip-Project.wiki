# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)
# Team Info:

Team name: μdip [micro-dip]

Team members :
- Andrew DiFranco
- Bryan Marquez
- SeungJun Ryu
- Yeongwoong Choi
- Zhi Yong Li
------
## Vision Statement:
This project is aimed at implementing advanced programs, which are for the dsPIC33CK256MP508 - Digital Signal Processor and meet the requisites of Microchip.

The main purposes are to learn fundamental skills for understanding the microcontroller and its protocol, to acquire principles of embedded system, and to rectify the codes which can result in misbehavior.

As goals which are given by Microchip can vary according to progress on the project, implementing codes related with CAN protocol on the microcontroller and testing it are crucial and initial goals.

## Feature List: 
* End-of-project deliverables:
     * Presentation to demonstrate CAN firmware on the Touch-CAN-LIN curiosity development board
     * Analysis document
     * Design document
     * Installation instructions
     * User manual
* Implementation:
     * Run demonstration on the dsPIC33EV 5V CAN-LIN STARTER KIT
     * CAN-FD protocols on curiosity
     * CAN 2.0 protocols on curiosity
     * Masking and filtering of message IDs
     * Sending and receiving capabilities for various message types between curiosity and starter
     * Collision detection and handling of arbitration 
* Possible project expansions:
     * Can sniffer
     * Connection between boards to simulate a CAN bus network
     * Graphical user interface that shows active registers (represented by 4 LED’s)

## UML Use Case Diagram: 

![Iteration_1 drawio](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/846e696d-9533-4326-89a0-666e793170e9)

## UI Sketches:
 In this project the main tasks are to establish CAN communication between nodules/ separate CAN interfaces. A possible GUI can be added to highlight which registers are active, the GUI being represented by a series of 4 LED's connected to the boards. The User Interface would likely be in a form of user manual, giving instructions on how to set up the DSC and interpret the GUI we create.

## Architecture:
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


