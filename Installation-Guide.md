
# Prototyping of applications requiring CAN/CAN-FD on dsPIC33C Digital Signal Controller (DSC)

Author of Installation Guide: Bryan M. Zhi Yong L.

Team name: μdip [micro-dip] 

Team members: Andrew DiFranco, Bryan Marquez, SeungJun Ryu, Yeongwoong Choi, Zhi Yong Li

Course name: Software Engineering (CS 4306)


## Brief project description

The purpose of this project is to develop firmware for the dsPIC33C Touch-CAN-LIN curiosity development board which will allow it to communicate using CAN (control area network). The on-board peripherals will also be used to provide user interaction, where the user may change the state of various peripherals, such as the switches, buttons, and touch pads, to alter how messages are sent onto the bus.

## Installation

In order to utilize the software created in this project, there is some software and hardware that you need to have access to. The software is available for free and can be downloaded through Microchip's website. The hardware will need to be obtained through other means, however. 

### MPLAB® X Integrated Development Environment (IDE)

Microchip's MPLAB X IDE is needed to both load the code onto each board. It can be found at on [Microchip's page for MPLAB X IDE](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/dsPIC33C-Touch-CAN-LIN-Development-Board-Users-Guide-DS70005531.pdf) for free. Just run the installer and follow the instructions.

![MPLAB X Download Page](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/Screenshot%20from%202023-12-09%2009-20-44.png?raw=true)

### MPLAB XC16 Compiler

In order to make alterations and load code onto the hardware, the compiler needs to be downloaded and added to your computer's PATH environment variable. Like the IDE, the XC16 compiler can be found on [Microchip's page for MPLAB XC compilers](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers) for free. Just run the installer and follow the instructions. Microchip has also created their own [installation guide for the XC16 compiler](https://microchipdeveloper.com/xwiki/bin/view/software-tools/xc16/install/).

![XC16 Compiler](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/Screenshot%20from%202023-12-09%2009-42-29.png?raw=true)

### CAN bus analyzer software

Microchip has created their own CAN analyzer software which allows you to see messages on the bus being transmitted in real time. The software can be found at the bottom of Microchip's [CAN BUS ANALYZER TOOL page](https://www.microchip.com/en-us/development-tool/apgdt002).

![Analyzer tool page](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/Screenshot%20from%202023-12-09%2009-57-59.png?raw=true)

### Physical hardware requirements 

The necessary physical components required to set up the demonstration includes:
* 1 USB Micro-B connector cable 
* 2 USB A to mini-B cables
* A DB9 serial splitter (1M 2F)
* dsPIC33C Touch-CAN-LIN curiosity development board
* dsPIC33EV 5V CAN-LIN starter kit

### Setting up the demonstration

The first thing that should be done before the demonstration is functional is loading both the dsPIC33C Touch-CAN-LIN curiosity development board and the dsPIC33EV 5V CAN-LIN starter kit with their necessary code. The code for both of these boards can be found in the main repository inside of the code folder. Within this folder you will find two downloadable MPLAB projects labeled for both of the boards.

> Placeholder for picture files

After both projects have been downloaded, open MPLAB X IDE and load one of the projects for either the dsPIC33EV 5V CAN-LIN starter kit or dsPIC33C Touch-CAN-LIN curiosity development board. This can be done by clicking the "Open Project" tool located at the far left of the toolbar and navigating to where the projects were stored.

![OpenProjSC](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/OpenProjectSC.png?raw=true)

Once the project has been opened, plug the respective board into your computer using either the USB Micro-B connector cable (for the curiosity) or one of the USB A to mini-B cables (for the starter kit). The code can now be loaded onto the board using the "Make and Program Device" tool in the toolbar. To signify that the code was successfully loaded, both boards will temporarily display flashing lights.

![Make&Program](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/Screenshot%20from%202023-12-13%2010-46-40.png?raw=true)

> **Note**:
>
> Although MPLAB X IDE is supposed to automatically detect and set a new device to work with the current project, this is not always the case, and the "Make and Program Device" tool will be grayed out. Sometimes you will need to manually set which tool is connected. To do this simply navigate to File > Project Properties. The Project Properties window will open and you will see a drop down menu for "Connected Hardware Tool". Click the drop down arrow and select the device that you previously connected to the computer. This should now allow you to load code onto the device. **If for some reason the device is not detected, try reloading the IDE. If that does not work then there may be an issue with the cable you are using.**
>
> ![ProjectProperties](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/Screenshot%20from%202023-12-13%2011-01-50.png?raw=true)

Now that both boards have their respective code loaded onto them, you can begin assembling the demonstration using all of the physical components that were previously mentioned in this installation guide. 
1) Start by connecting the CAN analyzer to your computer using one of the USB A to mini-B cables.
2) Connect the male connector of the serial splitter to the CAN analyzer, and both of the female connectors into each of the boards.
3) With the cables that you used to load the code onto both of the boards, connect the boards into any available USB port to supply power. They do not need to be connected to the same computer used to load them with code; any functioning USB port will work.

![CompleteSetup](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/PXL_20231212_215333395~2.jpg?raw=true)


4) Open the CAN analyzer software to begin setting up the message capturing. Go to Setup > Hardware Setup and input the following configurations:
     - CAN Bitrate Control - 250 Kbps
     - CAN Mode Control - Normal Mode 
     - Bus Termination Control - ON

![CanAnPic](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/raw/main/Pictures/Snipaste_2023-12-13_15-58-31.webp)

> Note:
>
> Make sure that you click "Set" to save the configurations.



## Hosting Website & Receive the Data 

>
>
In order to host the website locally, first you need to download [XAMPP](https://www.apachefriends.org/download.html)

XAMPP is a free and open-source cross-platform web server solution stack that includes the Apache HTTP Server, MariaDB database, and interpreters for scripting languages such as PHP and Perl.

![XAMPP Download](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/3f0e722c-5b45-4f7e-bd2f-dc6a28efaa37)

For more help on the installation: https://www.apachefriends.org/faq_windows.html

## Files that are required for hosting
 
The necessary files required to set up the XAMPP includes:
* [All PNGs](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/tree/main/code/Final%20Website)
* [micro.html](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/code/Final%20Website/micro.html)
* [start_now.php](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/code/Final%20Website/start_now.php)
* [styles.css](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/code/Final%20Website/styles.css)
* [testing.html](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/code/Final%20Website/testing.html)
* [toggleMenu.js](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/code/Final%20Website/toggleMenu.js)

## Setting up XAMPP

1. In the directory path of your XAMPP folder (e.g., C:\xampp).
2. Open the "htdocs" folder within the directory (e.g., C:\xampp\htdocs).
3. Create a new folder and name it "php_program." Move to this directory (C:\xampp\htdocs\php_program).
4. Transfer all the downloaded files, as instructed earlier, to the "php_program" directory.

Next, go back to the XAMPP folder. Locate and run "xampp-controller.exe". If it doesn't run correctly, try executing it as an administrator to avoid any permission issues.

![XAMPP controller](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/78fbed92-6339-4eaa-b250-ed5c3edb3efe)

Next, click "Start" for both the "Apache" and "MySQL" modules.


![XAMPP Start](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/283567dd-df4f-4f21-8ba6-8d889fc931f0)

Now, go to http://localhost/php_program/micro.html. If you followed the previous instructions correctly, you should now see the website hosted locally on your computer.



### *Demonstration Development Credits*

| Module / Program | Author |
| ---------------- | ------ |
| Curiosity board code | Bryan M. & Leo (Zhi) Y. |
| Website / database | Andrew D, YeongWoong C, & Leo (Zhi) Y. |

