# Requirements Analysis Document (RAD)

# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)

**Group members:**
- Bryan Marquez
- Zhi Yong Li
- Yeongwoong Choi
- SeungJun Ryu
- Andrew DiFranco

## 1) Introduction

### Purpose Of The System

Demonstrate control area network (CAN) communication via implementation of CAN firmware onto the dsPIC33C Digital Signal Controller (DSC). This firmware will ensure seamless communication and data exchange between the dsPIC33C DSC and any other separate nodes that share the same network. The system should showcase how CAN works, its flexibility regarding adding and removing nodes from a CAN network, and why it's chosen to be the primary communication method between devices in an automotive context.

### Scope Of The System

The system is comprised of the CAN analyzer, the PIC33EV 5V CAN-LIN STARTER KIT, and the dsPIC33C Touch-CAN-LIN curiosity development board connected together on a single common bus. Each device will be able to transmit and receive various messages on the bus, handle collisions, and filter messages based on their identification numbers. In order to accomplish these goals, the system will include the following:

1) Message Transmission And Reception

> * **Bit masking and filtering**: The project will implement the Bit masking and filtering mechanism into the dsPIC33C DSC board, ensure the transmitted bits  follows the correct operation within the CAN protocol.
 
> * **Message acknowledgement**:  This project will ensure the process of sending and receiving messages or data over the Controller Area Network (CAN).

> * **Various frames**:  In CAN communication, different types of frames are used to structure data. These include data frames, control frame, Cyclic redundancy check and begin and end frame. The project will ensure this is address correctly base om the format requirement.

> * **Inter-frame spacing**: We will ensure frames follow inter-frame spacing to prevent collisions and ensure efficient communication on the CAN bus. 

2) Error handling and detection

> * **Bit stuffing** : Ensure the bit stuffing is used in the frame to to prevent long sequences of identical bits misinterpreted the original data.

> * **Error frames**: Ensure Error frame is detected when occur in the CAN network. 
> * **Error counters**: We will implement a error counter to keep track of errors happen within the CAN network.

3) Bit timing

> * **Synchronization and mid-frame re-synchronization**: We will ensure all devices on the network are aligned in correct timing and can correctly interpret the data. We will also ensure it keep synchronization within a data frame.

4) Repeatability
> * **Sending Messages in succession** :  that the project should be capable of reliably reproducing the same results and behavior in a consistent and predictable manner, ensuring properly transmitted and received frame in order.

### Objectives And Success Criteria Of The Project

* **Connection between two digital signal controllers (DSC) that demonstrates *reliable* and *continuous* CAN communication similar to a bus that may be found within a motor vehicle.**

> This Primary objective is to establish CAN Feature on dsPIC33C Touch-CAN-LIN Curiosity Development Board and the dsPIC33EV 5V CAN-LIN STARTER KIT. We will ensure reliable and continuous communication between two board using CAN protocols.

* **Inclusion of user interaction with both the dsPIC33C Touch-CAN-LIN curiosity development board and dsPIC33EV 5V CAN-LIN STARTER KIT through the on-board peripherals.**

> We will ensure the CAN protocol is enabling between two board. Users should be able to engage with the development boards using the onboard peripherals, allowing them to send or receive CAN messages through CAN Bus Network.

* **Demonstrate function and usage of the CAN bus analyzer**

>  The project should demonstrate how a CAN Sniffer can be used to monitor and analyze the CAN communication. This includes showing the tool's 
>  capabilities for real-time monitoring, error detection, and data analysis within the CAN network.

### Definitions, Acronyms, And Abbreviations

**Masking & Filtering**- Masking and Filtering refers to a technique used to filter and selectively process CAN messages based on the content of their identifier.

**CAN** - Controller Area Network (CAN) is a data communication protocol utilized for broadcasting data and managing control systems.

**CAN-FD** - Controller Area Network Flexible Data-rate (CAN-FD), is an extension of CAN 2.0 that offers increased flexibility and higher data rates. It retains the same frame formats as CAN 2.0 but can switch to faster bit rates during data transmission.


### References

* CAN and CAN FD Protocol and Physical Layer Basics: https://mu.microchip.com/understanding-the-can-fd-protocol
* dsPIC33EV 5V CAN-LIN Starter Kit User’s Guide: https://ww1.microchip.com/downloads/en/DeviceDoc/50002311A.pdf
* dsPIC33C Touch-CAN-LIN Curiosity Development Board User’s Guide: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/dsPIC33C-Touch-CAN-LIN-Development-Board-Users-Guide-DS70005531.pdf
* dsPIC33CK1024MP710 Family Data Sheet: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/DataSheets/dsPIC33CK1024MP710-Family-Data-Sheet-DS70005496.pdf
* CAN Bus description from Wikipedia: https://en.wikipedia.org/wiki/CAN_bus

## 2) Current

The CAN protocol is a cost-effective communication option with real-time capabilities suitable for complex electrical environments. Various boards support the CAN protocol.

CAN is versatile and finds applications in a wide range of fields. While initially designed for interconnecting automotive devices, it has expanded into various industries. Crucial use-cases include agricultural equipment, navigational equipment, mechanical control, aircraft fueling systems, medical instruments, maritime applications such as ships, lighting control systems, and robotics.

For example, medical equipment manufacturers have integrated CAN into medical devices, and hospitals utilize CAN-based systems to control room components like lights, cameras, and X-ray machines.

Microchip Technology provides an Integrated Development Environment (IDE) known as MPLAB-X, offering powerful features such as visualized I/O operations, code debugging, and validation of embedded designs for microcontrollers and digital signal controllers. This tool allows for the implementation and testing of CAN communication codes compatible with the dsPIC33C family

## 3) Proposed System

### Overview

Control area network (CAN) protocol firmware will be implemented onto the dsPIC33C Touch-CAN-LIN curiosity development board and altered on the dsPIC33EV 5V CAN-LIN STARTER KIT to enable seamless CAN bus communication between both boards. In addition to enabling CAN bus communication between both boards, a CAN analyzer will be included to monitor the bus network and demonstrate functionality through viewing of messages and sending of messages with custom ID numbers. In practice, the functionality of the firmware on both boards will be identical with some differences due to the differences in digital signal controllers. 

The resulting network will consist of three nodes: the dsPIC33C Touch-CAN-LIN curiosity development board, the dsPIC33EV 5V CAN-LIN STARTER KIT, and the CAN analyzer. If time permits, then additional nodes and functionality of the firmware may be added. 

### Functional Requirements

- Both boards should be able to transmit and receive various message types.
- Masking and filtering of messages to ensure that both boards accept some messages while ignoring others.
- Both boards should be able to detect errors and act accordingly to allow continuity of the network.
- Basic user interactions on each board that allow messages of specific ID numbers to be sent onto the bus.
> At a minimum, the on-board switches on each board will be the primary means of user interaction.

### Non Functional Requirements 

- Usability

    - Users should be able to send messages onto the CAN bus via the on-board switches present on each board and through the use of the CAN analyzer software. Installation will also be clearly stated to allow any new user to analyze the CAN communication.

    - Due to the nature of this type of project, user usability is limited. In a real world scenario, the user would not be directly associated with the CAN network. Using the automotive context as an example, users simply interact with CAN peripherals while the CAN firmware takes care of everything else. Integration of a full environment of CAN peripherals that the user can interact with is not in the scope of this project. User interaction will only be limited to each board's on-board peripherals.

- Reliability

     - A notable characteristic of CAN nodes is how they react to errors during communication. Each node keeps track of how many errors occur during both reception and transmission. If too many errors are detected by a node, then that node is disabled. This is to ensure that corrupted nodes do not stay active on the network for too long.
     - The firmware should be able to adequately handle message errors to ensure that the network stays running. 

- Performance
	- The performance feature from the Microchip is to write codes, send them back and forth with the board. At this point we were able to take a step forward and test out the board if the code is working.

- Supportability
	- The IDE software, MPLAB® X IDE supports Windows, Linux, and macOS. The code will be then transferred to the CAN board.

- Implementation
	- The system is mainly used in a car to read in signals from sensors and switches and outputs to the user as a form of LED blinks or other connectable devices.

- Interface
	- There is no specific required User Interface. Interface for User will be mainly LEDs, and possibly other types of signal units.

- Packaging
	- The system used for IDE can be downloaded from Microchip > Tools and Resources > Develope > MPLAB® X IDE.
	- Code will be delivered to the CAN board using the IDE.

- Legal
	- The IDE software is provided by Microchip, free to download and use.

### System Models


- Scenarios

     - Initial Assumption:
          > Both boards should be turned on, initialized, and synchronized. Although not required, the CAN analyzer may be connected to the bus if traffic    is to to be monitored. In the context of a car, the car would simply turned on.
     - Normal function:
          > All nodes on the bus should be correctly synchronized to both receive and transmit messages on the bus. Nodes should be able to recognize when another message is taking priority and wait their turn.
     - What can go wrong:
          > Multiple nodes may send a message at the same time, causing a collision. Nodes should go through an arbitration process to determine which message will be sent onto the bus. In the event that a node loses arbitration, it should wait until the other node finishes broadcasting its message onto the bus before it attempts to send its message again.
     - Other activities:
          > A user may be sending multiple kinds of messages on the bus via the peripherals on the boards. In a more realistic context, such as that within a car, multiple nodes will be passively attempting to send their own messages onto the bus.
     - System state on completion:
          > The function of CAN communication will never come to completion unless turned off.

- Use Case Model
![Use Case Model](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/d42cf59b-ea8c-4ee5-a8b8-6ba8f20b035d)



- Object model

![Obj Diagram](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%203/ObjectModel.png)

- Dynamic model

![DyDiagram](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%203/DynamicDiag2.png)

### User interface—navigational paths and screen mock-ups

There are two User-interface applications to consider when describing CAN implementations; that of the developer (how we interact with the system) and that of the user (how they interface with the specific end products it's used in). 

The developer’s primary mode of interacting with the CAN interface is through the GUI of a CAN Analyzer (shown below):



**GUI to transmit messages onto the bus:**

![Transmit GUI](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%203/Transmit%20GUI.png) 

**GUI that displays bus traffic:**

![Bus Traffic GUI](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%203/Bus%20Traffic%20GUI.png) 

**CAN in Context:**

The most common end product that a typical “user” interfaces with CAN is through a vehicle. Below is some of the more common systems found within a car which rely on CAN BUS communication:
![Car Dashboard](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Iteration%203/CARLABEL.png) 

1: External Controls/ Indicators (L1)
Turn signal and headlamp control are selected by the driver toggling the lever switch as indicated by L(1). This change of position is sent to the ECU via CAN, where it will update the cars’ peripheries.

2: System Diagnostics (L2)
Most analog readouts (e.g. speed, rpm) tie directly to dashboard readout via mechanical means that do not employ the use of CAN. However, other functions such as temperature readouts are sent digitally using CAN protocols, replacing less accurate and cumbersome mechanical devices used in the past.

3: Climate Control (L3)
CAN connects a network of temperature sensors found within the cabin which provide feedback to climate control routines carried out by the ECU.

4: Infotainment Control (L4)
Volume control, input selection, are peripheries controlled by the driver and handled by the CPU onboard the dash. Even though information is not being sent to the ECU, a CAN bus internal to the infotainment is used to transmit these changes.

5: Acceleration Controls (L5)
Variable speed controls are still mostly mechanical, but sudden changes in acceleration (e.g. pressing the brakes) is still transmitted directly to ECU, which sends another message to toggle the brake light indicators.



## 4) Glossary
Masking & Filtering- Masking and Filtering refers to a technique used to filter and selectively process CAN messages based on the content of their identifier.

**CAN** - Controller Area Network (CAN) is a data communication protocol utilized for broadcasting data and managing control systems.

**CAN-FD** - Controller Area Network Flexible Data-rate (CAN-FD), is an extension of CAN 2.0 that offers increased flexibility and higher data rates. It retains the same frame formats as CAN 2.0 but can switch to faster bit rates during data transmission.

**Collision** - Collision occurs when two or more devices on the bus attempt to transmit a message simultaneously, resulting in a conflict. This conflict can lead to data corruption and errors in the communication process.

**Bit Time** - the "bit time" refers to the time taken for one complete bit to be transmitted on the CAN bus.

**Frame** - A frame is a structured unit of data used in computer networking to encapsulate and transmit information, containing elements like addressing, error-checking, and the actual data payload. It ensures organized and reliable data communication over networks.

**Inter-frame spacing** - Inter-frame spacing defines the time intervals between consecutive frames to prevent collisions and ensure efficient communication on the CAN bus.

**Bit Stuffing** - Bit stuffing is a technique used to maintain data integrity by inserting extra bits into the data stream when necessary to prevent long sequences of identical bits

**Collision** - Collision occurs when two or more devices on the bus attempt to transmit a message simultaneously, resulting in a conflict. This conflict can lead to data corruption and errors in the communication process.

**Microchip Technology made IDE** - Integrated Development Environment - which is named for MPLAB-X. 

# First Implementation

In order to initiate CAN functions, we need to obtain a CAN analyzer. We expect to get the CAN analyzer at a later stage, and have no code (pertaining to CAN protocols) to commit. Until then, we are currently writing code that manipulates the application layer (e.g. buttons, LED, temperature sensor, potentiometer) of both boards.