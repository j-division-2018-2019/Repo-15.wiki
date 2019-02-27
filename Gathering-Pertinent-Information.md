# Gathering Pertinent Information
***
## Need Statement
There is a need of a smart machine which can move on rope and can carry some payload.
## Rope Walking Robot

### Introduction
 
![logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSa2tfQ30goSBOKhDbK37_F8nprkhusaW3KUZqJpVGarf19qXnf )

Fig. Carrying the payload by load carrier.[1]

Applications of robotics are found in various fields like medical, engineering, inspection, automation and military. Domain-based robots have various objectives and tasks to perform. For example, military based robots are designed to perform critical tasks on or off the battlefield. Military men used to use ropes to move from one mountain terrain to another carrying payload with them. This was dangerous as well as difficult to travel for longer distances. A robot was developed to solve this problem which has four wheels. The wheels have to be fixed to a rope which allows the robot to move on it.[2]

# Existing Solutions
## (i) ME112 Sloth robot project
![sloth_robot](https://i.ytimg.com/vi/rBT2Zo-PL0w/maxresdefault.jpg)

### Introduction
A rope climbing robot using four bar mechanism, which enables the robot to climb over an inclined ropeway. In this research, our main aim is to achieve a desired coupler curve using a four bar mechanism.  [3]
### Mechanism
The robot uses a pair of identical four bar mechanisms, with 180º phase shift. The robot has two inverted L-shaped legs on the front side and a supporting pulley on the rear, using these it traverses across the rope. Hence, the design structure and complexity is less than the four-legged robots. Kinematic modeling is done using “Linkage” software and the desired coupler curve is obtained after simulation. The robot's mechanism is built using customized acrylic linkages and the body by using foam board. The input crank in the four bar mechanism is driven by a geared DC motor. The Robot’s movement is controlled wirelessly by TX2/RX2 radio frequency module.
### Components used
1.Micro Controller    
2.DC Motor dropping     
3.IR Sensors    
4.RF Modules   
5.Relays    
6.Battery  
[Video of this model](https://www.youtube.com/watch?v=rBT2Zo-PL0w&t=543s)
 
## (ii) Rope Climbing Robot with Surveillance Capability 

![Surveillance](https://i.ytimg.com/vi/6WCSvenmQAg/hqdefault.jpg)
### Introduction
In the past, different engineers and researchers developed robots capable of climbing for various purposes.These developed  
robots were capable of climbing the rope in both horizontal and vertical directions.  [4]
### Mechanism
The robot has the ability to perform surveillance using a camera mounted on top of the robot. The quality of the   
Transmitted video from the camera to the computer is clear and stable. Hence the developed robot is a good choice for surveillance purposes. In addition, it can be used to traverse floors of a building. It uses an IR sensor to sense strips attached at each floor. Once the strips are sensed, a dropping mechanism is activated in which a specific object is dropped to the targeted floor or location. The robot can work in automatic mode or manual through RF signals from an RF transmitter. But this robot is not so cost effective as it requires use of expensive HD cameras, and other sensors. 
### Components
1.Micro Controller  
2.DC Motor dropping   
3.IR Sensors  
4.RF Modules 
5.Relays  
6.Battery  
7.Camera  
[Click here to know more] http://www.mecs-press.org/ijisa/ijisa-v5-n9/IJISA-V5-N9-1.pdf
 
## (iii) Mini Rope Walking Robot
This is a very basic model of rope walking bot which can be made in very less time and is highly cost effective. It basically just consists of toy servo motors, arduino, some wires for connection and a material for body. The major drawbacks of this model are it it highly unstable, and cannot carry any payload. The model is not at all rugged and sturdy. [5]

### Mechanism
The mechanism is very simple. The front loop is pushed forward using a toy servo motor. Next, the middle servo motor closes both the ends together and then finally the third servo motor attached to the second loop is pulled ahead moving the entire assembly forward.

### Components Used
1. Three Toy Servos.
2. Arduino Nano.
3. Connecting Wires.
4. Battery.

[Video of this model.](https://www.youtube.com/watch?v=cXpUtTX2Yvg)

## (iv) Robot movement based on pulleys.
### Mechanism
The robot moves on pulleys. The robot senses the hand of the user and starts moving in the opposite direction .
The robot is rugged. The robot is not stable enough to carry the payload and move on the rope.
It uses arduino , wheels, DC motors, IR sensor, battery. [6]
### Components Used
1. Arduino.
2. Two DC motors.
3. Two Wheels.
4. IR sensor.

[Video of this model.](https://www.youtube.com/watch?v=2_zgnF4Ib2Y)

## Components used in the product and their working principle
   Sl.No|Components|Image|Working Principle|Related Links
   -|-|-|-|-
   1|Arduino Mega 2560|![arduino](https://www.makerlab-electronics.com/my_uploads/2017/03/11061-04c-e1490088011520.jpg)[7]|The Arduino Mega board is a micro controller based on the ATmega328|https://www.theengineeringprojects.com/2018/06/introduction-to-arduino-mega-2560.html/
   2|DC Motors(30rpm/60rpm)|![dc motor](https://images-na.ssl-images-amazon.com/images/I/419viMKXWyL._SX385_.jpg)[8]|Whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html
   3|2 Channel Relay|![relay](https://images-na.ssl-images-amazon.com/images/I/51kDjIhGVvL._SX342_.jpg)[9]|Controlling circuits by a low-power signal or when several circuits must be controlled by one signal|https://sites.google.com/site/summerfuelrobots/arduino-sensor-tutorials/2-channel-relay-module
   4|Potentiometer 10k|![potentiometer](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRhnyAFVj8EsEui6K58NIODLzC0_3CDiupL-jH7L4etrNcCmnTJ2w)[10]|For a wire having uniform area of cross section and uniform composition,the potential drop is directly proportional to the length of wire.|https://www.quora.com/What-is-the-principle-of-potentiometer
   5|Bread Board(440pts)|![breadboard](http://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Electronics-White-Breadboard.jpg/440px-Electronics-White-Breadboard.jpg)[11]|An array of conductive metal clips encased in a box made of white ABS plastic where each clip is insulated with another clips|https://www.engineersgarage.com/insight/how-breadboard-works
   6|IR Sensor|![ir sensor](https://4.imimg.com/data4/JE/MS/MY-1833510/arduino-ir-infrared-obstacle-avoidance-sensor-module-500x500.png)[12]|Emits IR rays in order to sense some aspects of the surroundings|https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/
   7|Stepper Motor 28BYJ48|![stepper](https://images-na.ssl-images-amazon.com/images/I/61Q8kZ-ERZL._SX425_.jpg)[13]|Unlike poles attract each other and like poles repel each other.| https://www.electricaltechnology.org/2016/12/stepper-motor-construction-types-and-modes-of-operation.html
   8|Stepper motor driver ULN2003|![driver](https://www.electan.com/images/thumbnails/1256984786.jpg.thumb_400x300.jpg)[14]|Provides the necessary current and voltage to a Stepper Motor so that it has a smooth operation|https://www.electronicshub.org/stepper-motor-driver-circuit/
   9|7805 IC|![ic](https://images-eu.ssl-images-amazon.com/images/I/419SxKpHoVL._SX342_QL70_.jpg)[15]|A voltage regulator IC maintains the output voltage at a constant value|https://electronicsforu.com/resources/learn-electronics/7805-ic-voltage-regulator
   10|Resistor Box|![resistor](https://5.imimg.com/data5/FN/KR/MY-9350262/10-k-ohm-resistor-1-4-watt-100-pack-500x500.jpg)[16]|Control the specific value of current to flow through the circuit|https://circuitglobe.com/resistance-box.html
   11|Toy servo SG90|![servo](https://i.ebayimg.com/images/g/X54AAOSwSj1ZhXlw/s-l300.jpg)[17]|The position sensor senses the position of the shaft from its definite position and feeds the information to the control circuit which controls the direction of rotation of the DC motor to get the required position|https://www.elprocus.com/servo-motor/
   12|LED assorted color|![leds](https://m.media-amazon.com/images/S/aplus-seller-content-images-us-east-1/ATVPDKIKX0DER/A2WIZBA4LZM5RA/cb98553a-1cf6-4bf9-8417-252427302b1c._CR0,0,1455,1455_PT0_SX300__.jpg)[18]|When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons|https://www.toppr.com/bytes/principles-of-led/
   13|Jumper Wire|![jumper wire](https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SX425_.jpg)[19]|Current flows through a conductor when potential difference is applied|

References
[1] https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSa2tfQ30goSBOKhDbK37_F8nprkhusaW3KUZqJpVGarf19qXnf 

[2] Kanza Zafar, Ibrahim M.Hussain, “Rope Climbing Robot with Surveillance Capability”, Int. J. of Intelligent Systems and Application, Vol.09, 2013, pp. 01-09.

[3] https://www.youtube.com/watch?v=rBT2Zo-PL0w&t=543s

[4] http://www.mecs-press.org/ijisa/ijisa-v5-n9/IJISA-V5-N9-1.pdf

[5] https://www.youtube.com/watch?v=cXpUtTX2Yvg 

[6] https://www.youtube.com/watch?v=2_zgnF4Ib2Y

[7] https://www.makerlab-electronics.com/my_uploads/2017/03/11061-04c-e1490088011520.jpg

[8] https://images-na.ssl-images-amazon.com/images/I/419viMKXWyL._SX385_.jpg

[9] https://images-na.ssl-images-amazon.com/images/I/51kDjIhGVvL._SX342_.jpg

[10] https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRhnyAFVj8EsEui6K58NIODLzC0_3CDiupL-jH7L4etrNcCmnTJ2w

[11] http://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Electronics-White-Breadboard.jpg/440px-Electronics-White-Breadboard.jpg

[12] https://4.imimg.com/data4/JE/MS/MY-1833510/arduino-ir-infrared-obstacle-avoidance-sensor-module-500x500.png

[13] https://images-na.ssl-images-amazon.com/images/I/61Q8kZ-ERZL._SX425_.jpg

[14] https://www.electan.com/images/thumbnails/1256984786.jpg.thumb_400x300.jpg

[15] https://images-eu.ssl-images-amazon.com/images/I/419SxKpHoVL._SX342_QL70_.jpg

[16] https://5.imimg.com/data5/FN/KR/MY-9350262/10-k-ohm-resistor-1-4-watt-100-pack-500x500.jpg

[17] https://i.ebayimg.com/images/g/X54AAOSwSj1ZhXlw/s-l300.jpg  

[18] https://m.media-amazon.com/images/S/aplus-seller-content-images-us-east-1/ATVPDKIKX0DER/A2WIZBA4LZM5RA/cb98553a-1cf6-4bf9-8417-252427302b1c._CR0,0,1455,1455_PT0_SX300__.jpg

[19] https://images-na.ssl-images-amazon.com/images/I/816-FhWxCnL._SX425_.jpg




-|-|-|-|
-|Stability|+|It is stable due to its 4 arms which are controlled by a very stable chain mechanism
-|Safety|+|It houses a pulley mechanism which has raised sides for payload safety
3|Rugged|++|It has a rigid structure along with the strong chain which unlike belt, doesn't slip
-|Remote control|0|The model is remotely operational
-|User Friendly|-|A little heavier than the other 4 models
-|-|-|-|
-|Stability|D
-|Safety|D
4|Rugged|D
-|Remote control|D
-|User Friendly|D