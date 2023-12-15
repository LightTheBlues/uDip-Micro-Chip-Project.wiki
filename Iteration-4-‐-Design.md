# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)

**Group members:**
- Bryan Marquez
- Zhi Yong Li
- Yeongwoong Choi
- SeungJun Ryu
- Andrew DiFranco
# System Design Document (SDD)
## Introduction

### Purpose of the system

The dsPIC33C family is a family of digital signal controllers (DSC) designed by Microchip to provide advanced sensing, control, and high performance in a variety of design applications. One of these applications is within automotive applications via providing full control area network (CAN) communication, which allows devices within an automobile to communicate efficiently and reliably through a single bus cable. 

Microchip would like our team to implement the firmware for CAN onto the dsPIC33C DSC to demonstrate CAN protocol that is present in all automobiles, and to demonstrate the capabilities of the dsPIC33C Touch-CAN-LIN curiosity development board. To do this, we will be creating a demonstration of a CAN network which includes the dsPIC33C touch-CAN-LIN curiosity board, Microchip's dsPIC33EV 5V CAN-LIN STARTER KIT, and Microchip's CAN bus analyzer. In order for this demonstrative CAN network to function properly, our team will write the firmware that allows both of the boards to communicate properly. Both simultaneously and individually.

### Design goals

Although subject to change due to continuous setbacks that are out of our control, our current design goals are as follows:

- Both boards will be able to both transmit and receive messages between one another.
- When working individually, both boards will still function properly when running without the presence of the other on the bus. 
- Firmware will include functionality that allows it to determine message arbitration in the event of a collision.
- The peripherals on both boards will be included to allow user interaction in some way. The current idea is to send message containing certain identifiers onto the bus when the user interacts with them.
- Each board will be able to be removed and added onto the bus at anytime. 
    - When one board is disconnected, the other board should continue communication with the bus analyzer without interruption. 
    - When a board is added onto the bus, the board that was already there should pick it up in communication.
- Each board will have a unique set of masks and filters which specifies which messages they should accept and which message they should ignore.

### Definitions, acronyms, and abbreviations

**CAN** - Stands for Control Area Network. These are small networks that allow devices to communicate through a single bus and without a central computer or server. Each device connected to the bus has equal privileges and can send messages onto the bus at anytime, which all devices will receive, but only some will process while the others will ignore it based on the message identifier.

**(CAN) Arbitration** - Arbitration is the process of collision resolution that happens in a CAN network. When two messages are sent onto the bus at the same time, causing a collision, both of the message identifiers are compared and the one with the lower value will win arbitration and will "take over" the bus. The other device that lost arbitration will attempt again to transmit its message onto the bus.

**Masking & Filtering** - Masking and Filtering refers to a technique used to filter and selectively process CAN messages based on the content of their identifier.

**Collision** - A collision occurs when two messages are sent onto the network at the same time and their bit values are not identical. Because only one message is allowed on the bus at the same time, but all devices are allowed to send messages at anytime, this is a common occurrence that is handled by the firmware.

### References

[Starter kit guide](https://ww1.microchip.com/downloads/en/DeviceDoc/50002311A.pdf)

[Starter kit store page (includes demo code)](https://www.microchip.com/en-us/development-tool/DM330018)

[Curiosity board guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/dsPIC33C-Touch-CAN-LIN-Development-Board-Users-Guide-DS70005531.pdf) 

[Curiosity board store page (includes demo code)](https://www.microchip.com/en-us/development-tool/EV97U97A)

[dsPIC33CK1024MP710 family Data Sheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/DataSheets/dsPIC33CK1024MP710-Family-Data-Sheet-DS70005496.pdf) (Curiosity Board)

[dsPIC33EV256GM106 family Data Sheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/dsPIC33EVXXXGM00X-10X-Family-Data-Sheet-DS70005144H.pdf) (Starter Kit)

[CAN Explained by Microchip](https://cdn.discordapp.com/attachments/1151989946836598826/1158544599653044265/CAN_Explained.pdf?ex=651ca23d&is=651b50bd&hm=8cbb67b80234285d353981085a003666460c694f63891f8b060bc6ff9ea49cbe&)

## Current software architecture 

Demo code for CAN communication is provided for the dsPIC33EV 5V CAN-LIN STARTER KIT is provided by Microchip. There is also demo code provided for the dsPIC33C Touch-CAN-LIN curiosity development board, but this does not include CAN communication. 

The demo code for the dsPIC33EV 5V CAN-LIN STARTER KIT does include CAN communication, but this will most likely only be used as a reference. Although code will be used whenever possible, new code will need to be written for the dsPIC33C touch-CAN-LIN curiosity board, and new code will need to be written to provide the additional functions talked about in the [design goals](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/wiki/Iteration-4%3A-Design/_edit#design-goals) section.

## Proposed software architecture

### Overview

Firmware will be developed to make the dsPIC33C touch-CAN-LIN curiosity board compatible with CAN communication so that it can communicate on a network that includes the dsPIC33EV 5V CAN-LIN STARTER KIT and Microchip's CAN analyzer. Both boards will have similar firmware that allows for CAN communication but with some differences to account for different board peripherals and capabilities. Each device will be able to be connected and disconnected from the bus at any time, and messages will be able to be sent and received by all three devices. 

A big component of the firmware will be its collision detection and error handling. Messages which are sent onto the bus at the same time by different devices will cause a collision, and arbitration must be performed by each device in order to determine which message will be sent onto the bus first. This will be done by comparing each device's hard coded message identifiers. Additionally, each device will have the capability of detecting when a message was not received correctly, and when another device may not be functioning properly. 

For a more in-depth description of what our firmware will be doing, and the features that it includes, read the PDF associated with the "CAN explained by microchip" link in the [references ](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/wiki/Iteration-4:-Design#references) section above.

Overall, the final product will give a general idea of how devices within a larger context, particularly in the context of an automobile, communicate. 

### Subsystem decomposition
![image](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/cbab0d30-e98f-4b74-b056-b5f4706328fe)



### Hardware/software mapping
![Mapping](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%205/HardWareMap.drawio.png)

Each hardware node within a CAN network is capable of executing all subsystems concerned with the reception and transmission of CAN communication. Each node in our network also contains optional Application layers (peripherals) that can be modified pertaining to use case. The CAN analyzer also contains an Application layer (implemented via GUI) that has already came pre-installed onto the device.

### Persisting data management

Because of the self-contained nature of embedded systems, and the functionality of CAN communication not requiring it, there is no persisting data management that has been planned. Both boards will contain a hard-coded set of message identifiers that they can send onto the bus. 

Including functionality for the embedded firmware to somehow communicate with an external database (if possible) is not within the scope of this project. That particular kind of functionality is also unlikely to help us reach any of our design goals or benefit the system as a whole. It is more likely that such a functionality would decrease the efficiency.

### Access control and security

Due to the nature of this project being mostly conceptual to what you would see in a traditional CAN bus network like inside of an automobile, there is no way to enforce any kind of access control or security of the firmware. The boards require power via connection to a computer, and the CAN communication can only be initiated by opening up the MPLAB X IDE and executing the code manually (to our current knowledge), so this gives any user direct access to every aspect of our firmware. If this is ignored, however, it is possible to make a very simple access control matrix that demonstrates what a user is able to do in terms of the on-board peripherals; this would be similar to the type of access that a driver would have while within an automotive system where their only access is to each in-car peripheral.

![Access control matrix](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%204/Access%20Control.png)

### Global software control

Timing and synchronization are very important in the context of CAN communication. Because each device needs to be constantly monitoring the bus in order to determine when the bus is free and when a collision has occurred, they need to be synchronized to a similar clock so that they all read from the bus simultaneously. 

Since each device needs to function independently from one another regardless if new devices are connected or disconnected from the bus, there cannot be a central clock that each device follows. Rather, the firmware within each device provides a function which allows them to continuously re-synchronize during communication. In particular, each device will attempt to re-synchronize at the moment it detects a new message on the bus. 

So, if the firmware is implemented correctly, there should be no concern over synchronization because it will be handled automatically. Also, devices who somehow become in-synchronized will eventually lose privilege of the bus completely.  

### Boundary conditions
On this project, initializing, finalizing and error analysis includes:

**Hardware** - Connecting the board to the computer with a data-transmit cable. Error analysis in Hardware includes testing with switches and touch CAN-LIN interacting with LED outputs and CAN Analyzer signals.

**Software** - Using MPLAB-X is primary aspect of software. With the program we can modify codes and implement them to the board. Error analysis in Software includes troubleshooting for failure of transmitting code to the board and modifying code based on the behaviour of the board as intended.


### Subsystem services

![Class Diagram drawio](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/5bec9827-399f-4ff3-afa1-73be98dfb1d5)


### Glossary
**CAN** - Stands for Control Area Network. These are small networks that allow devices to communicate through a single bus and without a central computer or server. Each device connected to the bus has equal privileges and can send messages onto the bus at anytime, which all devices will receive, but only some will process while the others will ignore it based on the message identifier.

**(CAN) Arbitration** - Arbitration is the process of collision resolution that happens in a CAN network. When two messages are sent onto the bus at the same time, causing a collision, both of the message identifiers are compared and the one with the lower value will win arbitration and will "take over" the bus. The other device that lost arbitration will attempt again to transmit its message onto the bus.

**Masking & Filtering** - Masking and Filtering refers to a technique used to filter and selectively process CAN messages based on the content of their identifier.

**Collision** - Collision occurs when two or more devices on the bus attempt to transmit a message simultaneously and their bit values are not identical, resulting in a conflict. This conflict can lead to data corruption and errors in the communication process. Because only one message is allowed on the bus at the same time, but all devices are allowed to send messages at anytime, this is a common occurrence that is handled by the firmware.

**CAN-FD** - Controller Area Network Flexible Data-rate (CAN-FD), is an extension of CAN 2.0 that offers increased flexibility and higher data rates. It retains the same frame formats as CAN 2.0 but can switch to faster bit rates during data transmission.

**Bit Time** - the "bit time" refers to the time taken for one complete bit to be transmitted on the CAN bus.

**Frame** - A frame is a structured unit of data used in computer networking to encapsulate and transmit information, containing elements like addressing, error-checking, and the actual data payload. It ensures organized and reliable data communication over networks.

**Inter-frame spacing** - Inter-frame spacing defines the time intervals between consecutive frames to prevent collisions and ensure efficient communication on the CAN bus.

**Bit Stuffing** - Bit stuffing is a technique used to maintain data integrity by inserting extra bits into the data stream when necessary to prevent long sequences of identical bits

**Microchip Technology made IDE** - Integrated Development Environment - which is named for MPLAB-X.

### Code Structure 

Website & Data Record: Andrew DiFranco, Yeongwoong Choi, Zhi Yong Li

> This includes a home page and an introduction to our project, primarily using HTML, CSS, and JavaScript.

> The CAN Bus Data Stream page was fully created by Andrew DiFranco. It incorporates PHP code for data recording, as well as HTML and CSS for the presentation.

![image](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/6debecb5-42bd-4123-9f1e-56aecdad6f87)

CAN Programmming: Bryan Marquez, Zhi Yong Li

> This is our attempt to implement the CAN protocol on the dsPIC33C Digital Signal Controller (DSC). Please note that this is not a finished product, and the major issues we encountered include incorrect timing and incorrect data assignment.

![image](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/854572ee-c666-4ec9-adda-82ee484e0aec)

### Appendix. Project Plan
![image](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/59a798fa-abfa-447b-866e-3f81f5f75e11)

Also an link to the RoadMap : [link](https://github.com/users/LightTheBlues/projects/9/views/2?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=60099593)
>
>
>
