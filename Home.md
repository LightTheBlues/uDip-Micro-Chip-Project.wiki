
# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)

Team name: μdip [micro-dip] 

Team members: Andrew DiFranco, Bryan Marquez, SeungJun Ryu, Yeongwoong Choi, Zhi Yong Li

University : Angelo State University 

Semester : Fall 2023

Course name: Software Engineering (CS 4306)


## Brief project description

The purpose of this project is to develop firmware for the dsPIC33C Touch-CAN-LIN curiosity development board which will allow it to communicate using CAN (control area network). Although some pre-written code developed by Microchip does already exist, the code does not make use of the dsPIC33CK1024MP710 digital signal controller's CAN capabilities. 

## What is CAN?

CAN (control area network) is a communication protocol that is used to handle the transmission of data between multiple nodes that all share a common bus. Each node has equal access to the bus and can transmit messages asynchronously whenever they have data that may be important elsewhere. This transmission is done in a broadcast manner, which means that all other nodes connected to the bus will receive the message, and will communicate that they have received said message. The broadcast method of communication creates reduced overhead in communication when compared to other communication protocols that use point-to-point communication, and also is more efficient in scenarios where the data needs to be received by multiple nodes. 

To handle cases where multiple nodes are attempting to transmit data onto the bus at once, CAN also facilitates an arbitration process to determine what messages are most important and which devices should "win" the bus. Each message transmitted onto the bus contains an ID that gets compared to all other message IDs that are present at that moment. The messages with the lowest ID will take over the bus, and all other devices whose message's lost arbitration will stop transmitting until the message with the winning ID is finished being transmitted. Following the end of this message, the other devices who lost arbitration will attempt to transmit their messages once again and the process will be repeated. 

Adding to the verbosity of CAN, it also contains methods of handling nodes that are not functioning correctly. Sometimes, a malfunctioning node may either transmit a corrupted message that does not follow standard message format, or it may receive messages incorrectly. To prevent these nodes from slowing down the bus or stopping it entirely, CAN incorporates error detection and fault confinement mechanisms. Malformed messages are identified through error-checking processes such as cyclic redundancy checks (CRC) and bit stuffing, allowing the system to detect transmission errors. In the event of a malfunctioning node, CAN employs error flags to notify other nodes about the issue without disrupting the entire network. Furthermore, error counters are utilized to keep track of the number of errors, enabling the system to take proactive measures, such as isolating the faulty node or triggering error-handling routines. This robust error-handling capability enhances the overall reliability and fault tolerance of the CAN communication protocol.

> The previous description of CAN is provided at a high level and does not explain every intricacy of the protocol. There are some aspects of 
> CAN which are handled automatically by the CAN modules found on Microchip's dsPIC microcontrollers, and cannot be understood even when 
> analyzing the code included in this project. You can learn more about CAN intricacies at the following links:
> 
> The [CAN bus Wikipedia page](https://en.wikipedia.org/wiki/CAN_bus)
>
> Microchip University's [CAN and CAN FD Protocol and Physical Layer Basics course](https://mu.microchip.com/understanding-the-can-fd-protocol)

# Quick Link Overview for Our Project
  RAD: [RAD and First Implementation](https://github.com/edogdu/software-engineering-course/wiki/Iteration-3:-RAD-and-First-Implementation)

  SSD: [System Design Document (SDD)](https://github.com/edogdu/software-engineering-course/wiki/Iteration-4:-Design)

  Installation: [Installation Guide](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/wiki/Installation-Guide)

  User Manual: [User Manual pages](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/wiki/User-Manual) 