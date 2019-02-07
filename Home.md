# Need Statement
Having a refreshable braille generating machine will help blind people to access information easily. The machine is supposed to send data from smart phones.
# Pertinent Information
# Introduction
Blindness is one of the largest disabilities in the world. From the statistics of world health organization 285 million people are visually challenged worldwide, 39 million people are blind and 246 have low vision. Visually challenged people can play an effective role in the society with the help of many assistive devices. In the modern world with rapid advancement in communication process, gadgets like cell phones and emails have become an inseparable part of modern lives. An electronic reading aid where the printed text was captured and it will recognize the character using the OCR system. The ARDUINO UNO board receives the ASCII representation of the character OCR system which correspondingly actuates the Braille display. The visually impaired person could understand the printed text when they touches the Braille setup. Other handheld devices that are developed for visually impaired people are web browser ultrasonic sensor for range measurement.

<img src="https://www.rnib.org.uk/sites/default/files/Z_uncontracted_grade_one_braille_explained.jpg" width="600">

Fig 1. Braille Code

**Braille** is a series of raised dots that can be read with the fingers by people who are blind or whose eyesight is not sufficient for reading printed material. Teachers, parents, and others who are not visually impaired ordinarily read braille with their eyes. Braille is not a language, but it is a code by which other languages may be written and read. The standard cells have one to six dots. The dots are arranged in two parallel columns of three positions each. Thus the Basic requirement for a person to use this device is that he/she should have a basic knowledge of the Braille letters. Braille symbols are formed within units of space known as braille cells. A full braille cell consists of six raised dots arranged in two parallel rows each having three dots. The dot positions are identified by numbers from one through six. Sixty-four combinations are possible using one or more of these six dots. A single cell can be used to represent an alphabet letter, number, punctuation mark, or even a whole word.

### Arduino Based Refreshable Braille Display

The project aims at implementing a refreshable Braille display controller that utilizes Arduino-an open source, cross platform prototyping tool based on easy-to-use hardware and software based on MCU20. It offers following suitable features:

•Ease of Programming: It can be easily re-programmed using the desktop software provided by Arduino manufacturers allowing the user to add/remove text files using a PC.

•Peripherals: Arduino board has in-built protection circuits and a reset button that allows the user to restart the program executed by the Micro-controller at any point of time along with in-built USB implementation for easy communication with PC.

•Cross-Platform: A program made for a particular Arduino can be used on other Arduino .

•Stand-alone System: All Arduino boards have inbuilt power regulators and can be powered via a USB cable or an external power supply that may be a wall-adapter or even a battery, allowing for portability.


***
# Solutions To Our Problem

## 1. Braille Cell With Arduino
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/ArduinoP20.jpg" width="400" height="600">

Fig 1. Representation of Cells in Braille form [1]

<br><img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Metec%20P20%20Braille.png" width="450" height="300">

Fig 2. Working of Cells in form of Braille [2]
<br><br>
The arduino board is handling the code for metec 5 x P20 braille cell to represent braille code. The potentiometer is controlling the speed at which the 5 x P20 braille cell should represent the braille code. Here, P20 braille cell is connected with Back-panel P20 to get the input from arduino.

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino UNO||Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|https://www.arduino.cc/en/Guide/Introduction|
|2.||Metec P20 Braille Cell|Braille-line with 40 x P20 Braille-cells with 8 Dots,driven by Piezo-actuators (bending type). Active Backpanel for 8 cells each, steckable. Flat or concave tactile surface without or with one inter-action button possible.|https://web.metec-ag.de/downloads/braille-line-p20-40-cell.pdf|
|3.|Potentiometer||A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat.|https://en.wikipedia.org/wiki/Potentiometer|
|4.|DC-to-DC converter||A DC-to-DC converter is an electronic circuit or electromechanical device that converts a source of direct current (DC) from one voltage level to another. It is a type of electric power converter. Power levels range from very low (small batteries) to very high (high-voltage power transmission).|https://en.wikipedia.org/wiki/DC-to-DC_converter|

## 2. Tactile Vision Substitution with Smartphone & Electro-Tactile Display

<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/hamsa-touch.jpg" width="500" height="300">

Fig 3. Tactile Braille Mechanism [3]
<br><br>
The system is composed of an electro-tactile display with 512 electrodes, the same number of optical sensors beneath each electrode, and a smartphone with a camera and an LCD. The smartphone acquires the surrounding view, conducts image processing and displays the image on the LCD. The image is captured by the optical sensors and converted to a tactile image by the electro-tactile display. 

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Phototransistor||The phototransistor is a device that is able to sense light levels and alter the current flowing between emitter and collector according to the level of light it receives|https://www.electronics-notes.com/articles/electronic_components/transistor/what-is-a-phototransistor-tutorial.php|
|2.|Electro-Tactile Display||An electro-tactile (electrocutaneous) display is a tactile display that directly activates sensory nerves in the skin by electrical current supplied from an electrode on the skin surface. Compared with a mechanical tactile display that is typically composed of vibrating pins, the electro-tactile display has several merits, such as thinness and mechanical robustness. However, there remain several issues to be solved, such as stabilization.|https://www.researchgate.net/publication/301711264_Electro-tactile_Display_Principle_and_Hardware|
|3.|Smartphone||Smartphones are a class of mobile phones and of multi-purpose mobile computing devices.|https://en.wikipedia.org/wiki/Smartphone|
 
## 3. Braille Writer
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Arduino%20Program%20Print%20Braille.png" width="600">

Fig 4. Arduino Based Braille Printing Mechanism [4]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino Nano, Stepper Driver, Bluetooth Transceiver Module, Stepper Motor, SG90 Continuous Rotation 360 Degree Servo Motor, Servo Motor SG-90 180 Degree, Jumper Wire, Arduino Voice Control||This prototype prints the braille mechanism on a paper which helps the blind people to read it. The mechanism behind this are creating linear motion for writer with the help of stepper motor, which provides high accuracy. To press braille mechanism in the paper, they needed up and down motion which was acquired with the help of servo meter. But this could also have been acquired with the help of solenoid actuator. A bluetooth module is set to go for arduino voice control.|https://www.instructables.com/id/Simple-Braille-Writer-Speech-to-Braille/|

## 4. Braille Embosser
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Braille%20Embosser.jpg" width="600">

Fig 5. Braille Embosser [5]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino Mega, RAMPS Board, Stepper Driver, End Stops, Servomotor, Linear-Motion Bearing, Stepper||In this prototype, the frame is built first using 3D printing. The encoder is the main part in the embosser. This prototype prints the braille mechanism on the paper.|https://www.instructables.com/id/OpenBraille-a-DIY-Braille-Embosser/|

## 5. Braille Translator

<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Rasberry%20Pie.png" width="500" height="300">

Fig 6. Braille Representation Using Raspberry Pi [6]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Raspberry Pi, LED Lights, Connecting Wires, PC Connection||This is a Braille Generator prototype created using Raspberry Pi.They use Raspberry Pi to convert from file txt that they get from their connected computer to the braille text.The LED visualize the Braille, and the box with 6 hole visualize the Braille. The holes can be exchanged with solenoid actuator, which will help the blind to read by using hand over the scripted braille and due to raised points out of 6 and they can recognize the character.|https://www.youtube.com/watch?v=Cs96dkFg2wA|

## 6. A Ring To Read Any Text
![](https://www.bbvaopenmind.com/wp-content/uploads/2015/04/BBVA-OpenMind-ventana-braile-reportaje-1-1-1.jpg)
Fig 7. Finger Reader [7]

Print is everywhere. But rarely does a menu, magazine, or business card get translated into Braille. For situations in which Braille text isn’t available, MIT researchers are developing a hyper-intelligent reading ring for the visually impaired.
Many of us learned to read dragging our finger across the paper to avoid getting lost. This intuitive gesture can help blind and visually impaired people to interpret printed text through a ring-like device that is able to recognize text and read it aloud.
The ring, developed by researchers at the MIT Media Laboratory, uses an algorithm specially created to recognize words, which in turn are then sent to a program that reads them aloud. As the person moves his/her finger across the page, the device emits signals –in the form of sounds or vibrations- to prevent switching lines unintentionally.
In its current stage of development, the ring must be connected to a computer that interprets and reads the text, but its creators are already developing a version that could run on a mobile phone.

## 7. OrCam MyReader

<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/orcam155_1.jpg" width="500" height="300">

<b>References:
1) https://forum.arduino.cc/index.php?topic=303357.0
2) https://www.youtube.com/watch?v=3zqth08wQBs
3) https://www.youtube.com/watch?v=dEWokSm-bdE
4) https://www.instructables.com/id/Simple-Braille-Writer-Speech-to-Braille/
5) https://www.instructables.com/id/OpenBraille-a-DIY-Braille-Embosser/
6) https://www.youtube.com/watch?v=Cs96dkFg2wA
7) https://www.bbvaopenmind.com/en/technology-for-blind-people-beyond-braille/
8) https://www.orcam.com/en/myreader2/
9) https://en.wikipedia.org/wiki/Braille
10) D. Sreenivasan, Dr. S. Poonguzhali ,”An Electronic
Aid for Visually Impaired in Reading Printed Text”,
International Journal of Scientific & Engineering
Research, Volume 4, Issue 5, May, 2013.
11) Riley, Mike (March 7, 2012). Programming your
Home: Automate with Arduino, Android, and your
computer(1st edition). ISBN 978-1-934356-90-6.
12) M. Smitha, T. Ayesha Rumana, “Talking Handheld
Device For Visually Challenged Person”, IJCSMC,
Vol. 2, Issue. 5, May 2013. 

***
