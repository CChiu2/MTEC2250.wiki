1. Who is it for?:

The project can be given to any typical demographic with the exception of children that's too young of age such as eight or ten. Preferably, the demographic is anyone older than ten and younger than seventy in any type of community as long as there isn't a great deal of weather hazard. Urban, suburban and even rural setting will be ideal. 

2. What is it for?:

Its main purpose is for entertainment purposes. It is used and played was as a toy but it could be developed as an experiment or a template for other similar project. 

3. When will it be used?:

The project is a simple RC Copter with motion control, it'll work in any places with RC Copters. The environment will not affect the project a great deal. It only requires somewhat open space depending on the size of the copters but otherwise it can be used in nearly all environment with the exception places that is experiencing bad weather.

4. Material Used:

An RC Copter that's pre-build and a pair of glove for motion control. It'll require a micro-controller such as the arduino and it would be used to communicate between two arduino. One will be located in the gloves while one is located in the copter. Buttons for on and off as well as wires to connect the different component will also be required.

5. Why does this need to exist:

Its simply build for the purpose of entertainment and more technically advance toy. It also serve as a template for other project that uses motion sensor to control movements of other object in the case that we need to control something remotely. 

6. How Does it Work:

The copter will function like it was made originally except the controller is replaced with a pair of glove with motion sensor. Specific gestures and movement will direct the copter in a specific direction and a mixture of both left and right hand will allow it to move in different directions. 

To complete this project I approached it from one component to the other. I move from one component to the next until I understand how the component work in hardware and software and then proceeded to combine them to form my project. The first of the component I worked with is the accelerometer since it is the simplest and I needed to do a tutorial on it. Getting the accelerometer to work took very little effort and it is rather simple. For documentation on accelerometer goto the tutorial.

#### Important Reminder Regarding the Accelerometer:(FUNCTIONAL)
When I was testing the accelerometer combined with the Nrf24l01 I ran into an odd problem where all three axis output 1023 over and over. This was obviously inaccurate and it wasn't later till I realize what was wrong. Please remember that VCC not only goes to 3.3V but also to analog reference. Due to this requirement, an additional breadboard is required to link VCC to 3.3V and then to analog reference. 

#### Component:

Nrf24l01 x2

Arduino Uno x1

Arduino Duemilanove x1

Breadboard x1 

Male to Female End Wires x16

Male to Male Wire x7

Accelerometer x1 

DC Motor x1

Transistor x1

Diode x1 

#### Project Simplification:

Due to the limited resources and time for the project as oppose to a refined project with the copter following the motion of my hand I will just work on the most basic function. At first, if I can get the copter to move up or down while moving my hand up and down is enough but since hacking or modifying an existing copter is far more difficult, the project was simplified to just making a motor work via increase to the y-axis by moving the controller upward.

#### The 3D Print:
![](https://github.com/CChiu2/MTEC2250/blob/master/3D%20Print.PNG)

The 3D Model on OnShape

The 3D print was design to fit the nano which it does perfectly. Unfortunately due to some trial and error, the uno was used instead but it still manage to fill the uno quite well. The holes on the side was design so it can sewn onto a glove. One of the wall of the 3D print was cut off for any part of the board that is sticking out of the print.

#### Nrf24l01:(FUNCTIONAL)
The next piece of component I was working with is the most essential, being the nrf24l01. The instruction were simple enough but I had difficulty installing it in the beginning. One of the board overheated and after re-checking the wire I discover I mixed up the VCC wire and the ground wire causing the arduino to overheat. The Nrf24l01 also require its own library to be downloaded and added into the arduino program. Using school computers, that mean I have to re-download these library every time I use them. 

Chart below explain which signal correspond with which pin on the arduino for the specific library
![](https://github.com/CChiu2/MTEC2250/blob/master/Chart%20for%20Nrf.PNG?raw=true)

(Picture is included in the link for other types of arduino or library)

[Resource for Nrf24l01](https://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo)

![](https://github.com/CChiu2/MTEC2250/blob/master/IMG_1601.JPG)

The Reciever

The Nrf24l01 is prone to power problem but having the base module eliminate most of those problems and allow the Nrf to receive 5V directly. The Nrf24l01 can act as both transmitter and receiver but for this project I do not need them to switch and in fact would be better if they do not switch roles. The code for them to switch roll was erased. 

In trying to figure out the code for the Nrf, I started with the GettingStarted example as the website recommended and took pieces of that code necessary to start the communication between the two Nrf24l01 and took out parts that were not necessary. 

Additional Note:
Beware of the nrf24l01 limited range and it can be rather delicate(but most likely the wire can come off easily) and may be prone to fail but most of the time it manage to send the signal without problem. 

![](https://github.com/CChiu2/MTEC2250/blob/master/Nrf%20Glove.JPG?raw=true)

The Transmitter Arduino Uno sewed onto a 3D print and on a glove along with the accelerometer on a breadboard. 

Originally, the nano was going to be used as they are designed to fit on the 3D print but since they required a special drive that only works on a mac I went back to using unos but the mac could not start two instance of the arduino IDE and I need both serial port to be open together. If I use one port the other will be forced to close. After testing it again today, I realize I could use two machine both of which are mac but the uno is already sewn onto the glove along with the 3D print so changing it back into nano isn't really a good option. 

Much of the testing after this is more code orientated such as using transferring the data from the accelerometer to the other arduino. The Nrf24l01 library also have an example for transferring data by using an object. The data was successfully sent and any accelerometer data from the uno transfer to the other arduino but each time I take it apart either a wire comes loose or I forgot to plug a certain pin in(the analog reference on the accelerometer). When I did get it all figured out I decide to move onto the motor. 

#### DC Motor:(NOT FUNCTIONAL)
Due to time and resource restrain the project have to be simplified. Instead of a portable battery, the power source will come directly from the computer via USB cables. The other aspect that was simplified was the copter itself. Lacking the resource to hack into a copter the interaction was simplified to moving the main controller which causes a motor to spin simulating what would happen if it was a full copter. However, the motor did not work as planned. The motor was spinning by itself regardless of the code. 

I tested the motor via different mean and determine that it wasn't a power problem. The other problem was that whenever I run a code and the motor begin to run, the arduino board suddenly fail to sync and every time I have to unplug the USB cable and re-plug it in to upload the code again. I suspect that this is a problem that links to the component. The motor requires a specific diode and transistor to control it unfortunately I do not have the proper component. When I did however, I found that the leg of the diode didn't even fit the breadboard. 
![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Motor.JPG)

The picture above shows the transistor and diode I used originally that came in the arduino box. 

[Resources for DC Motor: How to Spin a DC Motor with the Arduino](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/overview)

[Resources for DC Motor: Overview of DC Motor](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/overview)

#### The Code for the Transmitter:(FUNCTIONAL)
Note: The accelerometer can change their rest states based on where they are located. They will originally output numbers from 300-500 so therefore the code might require some test and changes. To organize things, its better to subtract the number of the rest state in analogRead(Axis) so the output will be close to 0. 
![](https://github.com/CChiu2/MTEC2250/blob/master/Code%20for%20Nrf.JPG)

The first two line is part of the Nrf24l0 and simply calls the library. The next three line is to setup the variables to store the accelerometer's data.

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Code%202.JPG)

These codes set up the radio and the object MyData is created to store the data I get from the accelerometer.

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Code%203.JPG)

Additional set up for the radio. These code open the communication for the two Nrf24l01 as well as set up the analog pins for the accelerometer.

![](https://github.com/CChiu2/MTEC2250/blob/master/Code%204.JPG)

These codes are specifically for the transmitter. It check if there is a connection between the two Nrf2fl01.

![](https://github.com/CChiu2/MTEC2250/blob/master/Code%205.JPG)

The final block of code output either two result. The first being a failure in which the Nrf24l01 fails to send, the second sends the data from the acceleromter as well as print them in the serial window for ensure the two Nrf24l01 are transmitting and receiving the same data.

####Code for Receiver:(NOT ENTIRELY FUNCTIONAL, IT RECIEVES THE DATA BUT THE CODE FOR THE MOTOR DOES NOT WORK)
The set up for the receiver is identical except for one line.

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Code%206.JPG)

This line determines that this arduino will be the reciever

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Code%207.JPG)

This setup is also identical except instead of the accelerometer pins, it sets up the pin for the motor.

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Code%208.JPG)

The code for the receiver. Like the transmitter it checks the connection and recieves the data. It prints out the accelerometer's data as well to ensure the data being transmitted is accurate. In addition, there's an if statement for the motor. When the y-axis changes from 0 to 50 or greater, the motor is to run.  

#### For the Future: 
Seeing as how simplified the project was for any future goals obviously the expansion of the gestural movement is first priority. Beside being able to just manipulate a motor by moving your head up it would be better to be able to move a flying helicopter and move its direction based on your hand. Basically, expanding into what the project originally was. Not to mention more refinement such as button to turn on the control and the helicopter as well as taking account to how it returns to your hand or land without crashing.