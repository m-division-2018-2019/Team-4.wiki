# Introduction
Blindness is one of the largest disabilities in the world. From the statistics of world health organization 285 million people are visually challenged worldwide, 39 million people are blind and 246 have low vision. Visually challenged people can play an effective role in the society with the help of many assistive devices. In the modern world with rapid advancement in communication process, gadgets like cell phones and emails have become an inseparable part of modern lives. An electronic reading aid where the printed text was captured and it will recognize the character using the OCR system. The ARDUINO UNO board receives the ASCII representation of the character OCR system which correspondingly actuates the Braille display. The visually impaired person could understand the printed text when they touches the Braille setup. Other handheld devices that are developed for visually impaired people are web browser ultrasonic sensor for range measurement.

<img src="https://www.rnib.org.uk/sites/default/files/Z_uncontracted_grade_one_braille_explained.jpg" width="600">

**Braille** is a series of raised dots that can be read with the fingers by people who are blind or whose eyesight is not sufficient for reading printed material. Teachers, parents, and others who are not visually impaired ordinarily read braille with their eyes. Braille is not a language, but it is a code by which other languages may be written and read. The standard cells have one to six dots. The dots are arranged in two parallel columns of three positions each [6]. Thus the Basic requirement for a person to use this device is that he/she should have a basic knowledge of the Braille letters. Braille symbols are formed within units of space known as braille cells. A full braille cell consists of six raised dots arranged in two parallel rows each having three dots. The dot positions are identified by numbers from one through six. Sixty-four combinations are possible using one or more of these six dots. A single cell can be used to represent an alphabet letter, number, punctuation mark, or even a whole word.

### Arduino based Refreshable Braille Display

The project aims at implementing a refreshable Braille display controller that utilizes Arduino-an open source, cross platform prototyping tool based on easy-to-use hardware and software based on MCU20. It offers following suitable features:

•Ease of Programming: It can be easily re-programmed using the desktop software provided by Arduino manufacturers allowing the user to add/remove text files using a PC.

•Peripherals: Arduino board has in-built protection circuits and a reset button that allows the user to restart the program executed by the Micro-controller at any point of time along with in-built USB implementation for easy communication with PC.

•Cross-Platform: A program made for a particular Arduino can be used on other Arduino .

•Stand-alone System: All Arduino boards have inbuilt power regulators and can be powered via a USB cable or an external power supply that may be a wall-adapter or even a battery, allowing for portability.


***
# Solutions To Our Problem
## 1. Braille Writer
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Arduino%20Program%20Print%20Braille.png" width="600">

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|1. Arduino Nano, Stepper Driver, Bluetooth Transceiver Module, Stepper Motor, SG90 Continuous Rotation 360 Degree Servo Motor, Servo Motor SG-90 180 Degree, Jumper Wire, Arduino Voice Control||Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|https://www.arduino.cc/en/Guide/Introduction|
|2.|Stepper Driver||The A4988 is a microstepping driver for controlling bipolar stepper motors which has built-in translator for easy operation. This means that we can control the stepper motor with just 2 pins from our controller, or one for controlling the rotation direction and the other for controlling the steps.|https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/|
|3.|Bluetooth Transceiver Module||This Bluetooth module can easily achieve serial wireless data transmission. Its operating frequency is among the most popular 2.4GHz ISM frequency band (i.e. Industrial, scientific and medical). It adopts Bluetooth 2.0+EDR standard. In Bluetooth 2.0, signal transmit time of different devices stands at a 0.5 seconds interval so that the workload of bluetooth chip can be reduced substantially and more sleeping time can be saved for bluetooth. This module is set with serial interface, which is easy to use and simplifies the overall design/development cycle.|http://wiki.sunfounder.cc/index.php?title=Bluetooth_Transceiver_Module_HC-06|
|4.|Stepper Motor||A stepper motor or step motor or stepping motor is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed.|https://en.wikipedia.org/wiki/Stepper_motor|
|5.|SG90 Continuous Rotation 360 Degree Servo Motor||This TowerPro SG90 Continuous Rotation 360 Degree Servo Motor is special among all the available servo motors because its operation is very different from that of a standard servo. As instead of going to a specified angle, this servo will be static at a 1.5ms pulse, a longer pulse gives forward rotation and a shorter pulse give backward rotation.It equips Carbon Fiber Gears which makes the servo motor much lighter than same metal gear motor.|https://robu.in/product/towerpro-sg90-continuous-rotation-360-degree-servo-motor/|
|6.|Servo Motor SG-90 180 Degree||Servo motors operates from 4.8V to 6.5V, the higher the voltage higher the torque we can achieve, but most commonly they are operated at +5V.servo motors can rotate only from 0° to 180° due to their gear arrangement so make sure you project can live with the half circle if no, you can prefer for a 0° to 360° motor or modify the motor to make a full circle. The gears in the motors are easily subjected to wear and tear, so if your application requires stronger and long running motors you can go with metal gears or just stick with normal plastic gear.|https://components101.com/servo-motor-basics-pinout-datasheet|
|7.|Jumper Wire||A jump wire (also known as jumper wire, or jumper) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering.|https://en.wikipedia.org/wiki/Jump_wire|
|8.|Arduino Voice Control||Arduino via Bluetooth, voice commands, and responds back to finish with Serial.print. You will receive your responses aloud from your mobile device.|https://play.google.com/store/apps/details?id=appinventor.ai_cempehlivan92.Arduino_Sesli_Kontrol|
## 2. Braille Embosser
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Braille%20Embosser.jpg" width="600">

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Arduino Mega||Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|https://www.arduino.cc/en/Guide/Introduction|
|2.|RAMPS Board||In RAMPS, the resistors and capacitors are now surface mount to fit more passive components. This does add another set of steps to assembly, but we stuck with larger sizes to make it fairly painless.|https://reprap.org/wiki/RAMPS_1.4|
|3.|Stepper Driver||The A4988 is a microstepping driver for controlling bipolar stepper motors which has built-in translator for easy operation. This means that we can control the stepper motor with just 2 pins from our controller, or one for controlling the rotation direction and the other for controlling the steps.|https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/|
|4.|End Stops||Hardware endstops are electrically connected to the endstop ports of the printer control board and will provide a signal when the endstop condition is met.|http://marlinfw.org/docs/hardware/endstops.html|
|5.|Servomotor||A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.|https://en.wikipedia.org/wiki/Servomotor|
|6.||Linear-Motion Bearing|A linear-motion bearing or linear slide is a bearing designed to provide free motion in one direction.|https://en.wikipedia.org/wiki/Linear-motion_bearing|
|7.|Stepper||A stepper is a device used in the manufacture of integrated circuits (ICs) that is similar in operation to a slide projector or a photographic enlarger.|https://en.wikipedia.org/wiki/Stepper|
## 3. Braille Cell With Arduino
 <img src="https://github.com/m-division-2018-2019/Team-4/blob/master/ArduinoP20.jpg" width="400" height="600"> <img src="https://github.com/m-division-2018-2019/Team-4/blob/master/Metec%20P20%20Braille.png" width="450" height="300">

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.||Metec P20 Braille Cell|Braille-line with 40 x P20 Braille-cells with 8 Dots,driven by Piezo-actuators (bending type). Active Backpanel for 8 cells each, steckable. Flat or concave tactile surface without or with one inter-action button possible.|https://web.metec-ag.de/downloads/braille-line-p20-40-cell.pdf|
|2.|Arduino UNO||Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|https://www.arduino.cc/en/Guide/Introduction|
|3.|Potentiometer||A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat.|https://en.wikipedia.org/wiki/Potentiometer|
|4.|DC-to-DC converter||A DC-to-DC converter is an electronic circuit or electromechanical device that converts a source of direct current (DC) from one voltage level to another. It is a type of electric power converter. Power levels range from very low (small batteries) to very high (high-voltage power transmission).|https://en.wikipedia.org/wiki/DC-to-DC_converter|
## 4. Tactile Vision Substitution with Smartphone & Electro-Tactile Display
<img src="https://github.com/m-division-2018-2019/Team-4/blob/master/hamsa-touch.jpg" width="500" height="300">

|SL. No.|Electronics|Mechanical|Mechanism/Working Principle Identified|Links|
|-------|-----------|----------|--------------------------------------|-----|
|1.|Phototransistor||The phototransistor is a device that is able to sense light levels and alter the current flowing between emitter and collector according to the level of light it receives|https://www.electronics-notes.com/articles/electronic_components/transistor/what-is-a-phototransistor-tutorial.php|
|2.|Electro-Tactile Display||An electro-tactile (electrocutaneous) display is a tactile display that directly activates sensory nerves in the skin by electrical current supplied from an electrode on the skin surface. Compared with a mechanical tactile display that is typically composed of vibrating pins, the electro-tactile display has several merits, such as thinness and mechanical robustness. However, there remain several issues to be solved, such as stabilization.|https://www.researchgate.net/publication/301711264_Electro-tactile_Display_Principle_and_Hardware|
|3.|Smartphone||Smartphones are a class of mobile phones and of multi-purpose mobile computing devices.|https://en.wikipedia.org/wiki/Smartphone|

***
