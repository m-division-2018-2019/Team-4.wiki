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
## 1. Braille Writer
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Arduino%20Program%20Print%20Braille.png" width="600">

Fig 2. Arduino Based Braille Printing Mechanism [1]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino Nano, Stepper Driver, Bluetooth Transceiver Module, Stepper Motor, SG90 Continuous Rotation 360 Degree Servo Motor, Servo Motor SG-90 180 Degree, Jumper Wire, Arduino Voice Control||This prototype prints the braille mechanism on a paper which helps the blind people to read it. The mechanism behind this are creating linear motion for writer with the help of stepper motor, which provides high accuracy. To press braille mechanism in the paper, they needed up and down motion which was acquired with the help of servo meter. But this could also have been acquired with the help of solenoid actuator. A bluetooth module is set to go for arduino voice control.|https://www.instructables.com/id/Simple-Braille-Writer-Speech-to-Braille/|

## 2. Braille Embosser
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Braille%20Embosser.jpg" width="600">

Fig 3. Braille Embosser [2]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino Mega, RAMPS Board, Stepper Driver, End Stops, Servomotor, Linear-Motion Bearing, Stepper||In this prototype, the frame is built first using 3D printing. The encoder is the main part in the embosser. This prototype prints the braille mechanism on the paper.|https://www.instructables.com/id/OpenBraille-a-DIY-Braille-Embosser/|

## 3. Braille Cell With Arduino
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/ArduinoP20.jpg" width="400" height="600">

Fig 4. Representation of Cells in Braille form [3]

<br><img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Metec%20P20%20Braille.png" width="450" height="300">

Fig 5. Working of Cells in form of Braille [4]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.||Metec P20 Braille Cell|Braille-line with 40 x P20 Braille-cells with 8 Dots,driven by Piezo-actuators (bending type). Active Backpanel for 8 cells each, steckable. Flat or concave tactile surface without or with one inter-action button possible.|https://web.metec-ag.de/downloads/braille-line-p20-40-cell.pdf|
|2.|Arduino UNO||Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|https://www.arduino.cc/en/Guide/Introduction|
|3.|Potentiometer||A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat.|https://en.wikipedia.org/wiki/Potentiometer|
|4.|DC-to-DC converter||A DC-to-DC converter is an electronic circuit or electromechanical device that converts a source of direct current (DC) from one voltage level to another. It is a type of electric power converter. Power levels range from very low (small batteries) to very high (high-voltage power transmission).|https://en.wikipedia.org/wiki/DC-to-DC_converter|

## 4. Tactile Vision Substitution with Smartphone & Electro-Tactile Display

<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/hamsa-touch.jpg" width="500" height="300">

Fig 6. Tactile Braille Mechanism [5]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Phototransistor||The phototransistor is a device that is able to sense light levels and alter the current flowing between emitter and collector according to the level of light it receives|https://www.electronics-notes.com/articles/electronic_components/transistor/what-is-a-phototransistor-tutorial.php|
|2.|Electro-Tactile Display||An electro-tactile (electrocutaneous) display is a tactile display that directly activates sensory nerves in the skin by electrical current supplied from an electrode on the skin surface. Compared with a mechanical tactile display that is typically composed of vibrating pins, the electro-tactile display has several merits, such as thinness and mechanical robustness. However, there remain several issues to be solved, such as stabilization.|https://www.researchgate.net/publication/301711264_Electro-tactile_Display_Principle_and_Hardware|
|3.|Smartphone||Smartphones are a class of mobile phones and of multi-purpose mobile computing devices.|https://en.wikipedia.org/wiki/Smartphone|

## 5. Braille Translator

<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Rasberry%20Pie.png" width="500" height="300">

Fig 7. Braille Representation Using Raspberry Pi [6]

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Raspberry Pi, LED Lights, Connecting Wires, PC Connection||This is a Braille Generator prototype created using Raspberry Pi.They use Raspberry Pi to convert from file txt that they get from their connected computer to the braille text.The LED visualize the Braille, and the box with 6 hole visualize the Braille. The holes can be exchanged with solenoid actuator, which will help the blind to read by using hand over the scripted braille and due to raised points out of 6 and they can recognize the character.|https://www.youtube.com/watch?v=Cs96dkFg2wA|

<b>References:
1) https://www.instructables.com/id/Simple-Braille-Writer-Speech-to-Braille/
2) https://www.instructables.com/id/OpenBraille-a-DIY-Braille-Embosser/
3) https://forum.arduino.cc/index.php?topic=303357.0
4) https://www.youtube.com/watch?v=3zqth08wQBs
5) https://www.youtube.com/watch?v=dEWokSm-bdE
6) https://www.youtube.com/watch?v=Cs96dkFg2wA
7) Soo-Chang Pei, and Yu-Ying Wang, “Census-based
Vision for Auditory Depth Images and Speech
Navigation of Visually Impaired Users “ , IEEE
Transactions on Consumer Electronics, Vol. 57, No.
4, November, 2011. 
8) Francisco CMB Oliveira, Francis Quek, Member,
IEEE, Heidi Cowan, and Bing Fang, “The Haptic
Deictic System-HDS: Bringing Blind Students to
Mainstream Classrooms”, IEEE Transactions on
Haptics, vol. 5, no. 2, April-June,2012.
9) D. Sreenivasan, Dr. S. Poonguzhali ,”An Electronic
Aid for Visually Impaired in Reading Printed Text”,
International Journal of Scientific & Engineering
Research, Volume 4, Issue 5, May, 2013.
10) Joshi Kumar.A.V, Visu.A, Mohan Raj.S, Madhan
Prabhu.T , Kalaiselvi.V.K.G,” PENPAL- Electronic
Pen Aiding Visually Impaired in Reading and
Visualizing Textual Contents”, IEEE International
Conference on Technology for Education, June, 2011.
11) Riley, Mike (March 7, 2012). Programming your
Home: Automate with Arduino, Android, and your
computer(1sted.). Pragmatic bookshelf .Pp.200.
ISBN 978-1-934356-90-6.
12) Rex, E.J., Koenig, A.J Wormsley, D.P. & Baker ,
R.L. (1994) . Foundations of Braille litreacy. New
York: American Foundation for the Blind.
13) K. Mahesh, Dr.K.Kuppusamy, L.Santhoshi , “Web
Browsing For Visually Impaired People Through
Handheld Devices”,International Journal of
Engineering Research and Applications (IJERA)
ISSN: 2248-9622Vol. 2, Issue 3, May-June, 2012.
14) M. Smitha, T. Ayesha Rumana, “Talking Handheld
Device For Visually Challenged Person”, IJCSMC,
Vol. 2, Issue. 5, May 2013.
15) Ashwini Naik, Dr. M S Panse “Modeling of
Ultrasonic Sensor for Range Measurement for
Visually Impaired”, International Journal of
Emerging Technology and Advanced Engineering,
Volume 2, Issue 4, April 2012.
16) Filippo Battaglia and Giancarlo Iannizzotto,“An
Open Architecture to Develop a Handheld Device for
Helping Visually Impaired People”, IEEE
Transactions on Consumer Electronics, Vol. 58, No.
3, August 2012. 


***
