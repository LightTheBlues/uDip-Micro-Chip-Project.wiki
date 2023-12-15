## Summary
This is a step-by-step guide that instructs the user on how to set up an environment for our website, how to use it, and how to interpret results. By the end, a user should be able to analyze CAN2.0 communication between the Starter Kit and the CAN analyzer.

## Necessary Components
* HTML/PHP Docs found in Github
* Starter Kit Evaluation Module
* DB-9 Port
* USB-type B
* CAN Bus Analyzer
* Microchip CAN Bus Analyzer software
* Any php local hosting app (XAMPP recommended)

## Set-up: Hardware Environment
1. Connect the Analyzer to your local device
2. Connect the Start Kit to any power source via the USB-type B
3. Connect both the Analyze and Starter Kit to each other with the DB-9 Port <br>
Everything should look like this before we set up the software:

![hardwaresetup](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/7059b9b5-7bb9-4dbb-b184-7db9dcbba466)
![Analyzer Setup](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/assets/144945400/9c24db23-7a59-4408-8a8d-339a19858d46)

## Set-up: Digital Environment
1. Access our groups github (https://github.com/LightTheBlues/uDip-Micro-Chip-Project) and access our code folder -> Final Website folder <br>
2. Download every html/ png/ js/ php script in their and make sure they are located within the same directory on your local device <br>
3. Download XAMMP (or any other php hosting app of your choice) and enable it to host micro.html. Open micro.html to ensure it is live and every link can be accessed <br>
### Downloading CAN Bus Analyzing Software
1. Navigate to this website: (https://www.microchip.com/en-us/development-tool/apgdt002) and locate the install package for the analyzer <br>
2. Once the software is installed, open it and navigate to Setup <br>
![setup1](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/setupSoft1.png) <br>
3. Click “Log File Setup” and click “Browse”. Set a file path to the same directory your github scripts are located in. Ensure to Enable log file.<br>
![setup2](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/setupsoft2.png) <br>
![setup3](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/setup3.png)<br>
![enable](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/EnableFile.png)<br>
<br>At this point, the board should be automatically set in “Transmit” mode and should be pushing messages onto the bus. Check this my clicking tools -> Rolling trace to see CAN bus activity. <br>
4. To transmit messages onto the bus, set the Starter kit to “Receive Mode” By holding the Master Clear button (center of the device) along with any of the three other buttons until lights start flashing. You are now in Receive Mode. To go back to Transmit Mode (just press the Master Clear button once). Now Access tools and select “Transmit”.<br>
![transmit](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/transmit.png) <br>
5. Enter in valid values for ID, DLC, DATS, PERIOD, and REPEAT. If you want to have an address of 123, send four data buffers to the bus, in 100msec intervals to be repeated twice, you would fill out values like so: 123, 4, 1, 1, 1, 1, 100, 2. Then click send. <br>
![transmit](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/TransmitData.png) <br>

## Analyzing Results
> You have to put the .CAN file in the C:XAMPP/htdocs/php_program/ folder.

1. While data is still being sent to the bus, open up micro.html and click on the menu, then click start now <br>
![menu](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/menu.png)
2. Click the start button and wait 15 seconds for results to begin to generate <br>
![results](https://github.com/LightTheBlues/uDip-Micro-Chip-Project/blob/main/Pictures/CANANA.png)
3. When wanting to analyze results live, press pause. Press Continue when ready and press “Save File” when done. This should generate a .txt file (saved to your downloads folder) of the results analyzed on screen.
<br>

### Interpretating Data <br>
Important Information about the analyzed message is shown within the website and the generated .txt file. Here we can see at what time a message was sent, the type of message (receive or transmit denoted by RX and TX respectively), the address of the sender, the number of data buffers sent (In the above example we are sending 6 data frames by setting DLC to 6 and populating values from DATA0-DATA5).
