*There was an overview in the introduction section originally (idk why)*

**Responsibilities:**

**Intro & current system: Yeong & Leo**

**System models & overview: Bryan & Andrew**

**Glossary & nonfunctional & functional requirements: Jun**

# Requirements Analysis Document (RAD)

# First Implementation

## 1) Introduction

### Purpose of the system

Demonstrate control area network (CAN) communication via implementation of CAN firmware onto the dsPIC33C Digital Signal Controller (DSC). This firmware will ensure seamless communication and data exchange between the dsPIC33C DSC and any other separate nodes that share the same network. The system should showcase how CAN works, its flexibility regarding adding and removing nodes from a CAN network, and why it's chosen to be the primary communication method between devices in an automotive context.

### Scope of the system

**I'm just brainstorming (please feel free to adjust). The bullet points may be movable to be included as individual objectives in the next section idk**

1) Message transmission and reception
* Bit masking and filtering
* Message acknowledgement
* Various frames (data frames, error frames, remote frames, overload frames)
* Inter-frame spacing
2) Error handling and detection
* Bit stuffing
* Error frames
* Error counters
3) Bit timing
* Synchronization and mid-frame re-synchronization 
4) Repeatability
* Sending Messages in succession

### Objectives and success criteria of the project

* **Connection between two digital signal controllers (DSC) that demonstrates *reliable* and *continuous* CAN communication similar to a bus that may be found within a motor vehicle.**

* Inclusion of user interaction with both the dsPIC33C Touch-CAN-LIN curiosity development board and dsPIC33EV 5V CAN-LIN STARTER KIT through the on-board peripherals.

* Demonstrate function and usage of the CAN bus analyzer.

### Definitions, acronyms, and abbreviations

**Go over the meanings of words previously mentioned in the intro. More definitions will be added later as the document is being written**

**Masking & Filtering**- Masking and Filtering refers to a technique used to filter and selectively process CAN messages based on the content of their identifier.

**CAN** - Controller Area Network (CAN) is a data communication protocol utilized for broadcasting data and managing control systems.

**CAN-FD** - Controller Area Network Flexible Data-rate (CAN-FD), is an extension of CAN 2.0 that offers increased flexibility and higher data rates. It retains the same frame formats as CAN 2.0 but can switch to faster bit rates during data transmission.

**Collision** - Collision occurs when two or more devices on the bus attempt to transmit a message simultaneously, resulting in a conflict. This conflict can lead to data corruption and errors in the communication process.

**Bit Time** - the "bit time" refers to the time taken for one complete bit to be transmitted on the CAN bus.

**Frame** - A frame is a structured unit of data used in computer networking to encapsulate and transmit information, containing elements like addressing, error-checking, and the actual data payload. It ensures organized and reliable data communication over networks.

### References

* CAN and CAN FD Protocol and Physical Layer Basics: https://mu.microchip.com/understanding-the-can-fd-protocol
* dsPIC33EV 5V CAN-LIN Starter Kit User’s Guide: https://ww1.microchip.com/downloads/en/DeviceDoc/50002311A.pdf
* dsPIC33C Touch-CAN-LIN Curiosity Development Board User’s Guide: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/dsPIC33C-Touch-CAN-LIN-Development-Board-Users-Guide-DS70005531.pdf
* dsPIC33CK1024MP710 Family Data Sheet: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/DataSheets/dsPIC33CK1024MP710-Family-Data-Sheet-DS70005496.pdf
* CAN Bus description from Wikipedia: https://en.wikipedia.org/wiki/CAN_bus

## 2) Current

## 3) Proposed System

### Overview
### Functional requirements
### Non functional requirements 

- Usability
- Reliability
- Performance
- Supportability
- Implementation
- Interface
- Packaging
- Legal

### System Models


- Scenarios
- Use case model
- Object model
- Dynamic model
- User interface—navigational paths and screen mock-ups


## 4) Glossary
