# **GATHERING PERTINENT INFORMATION**

# **INTRODUCTION**

India is filled with a lot of traditions and we can find different tradition and culture in every part of the country. The most common tradition is to draw a rangoli in front of the house daily or on special occasions. Indian women can be called the expertise in drawing rangoli's. As the time and life style is changing people have become busy and they don't have enough time to draw rangoli drawing in front of the house. As time is changing the technology is developing to make the life of people easier. Rangoli is india's tradition and to save that tradition, a new machine can be developed which can draw rangoli and fill colour's in the design. This could help people to save time in drawing the rangoli.  

## **SOURCES**
  Blogs, technical websites, youtube, Instructables.
## **Existing solution**

### 1. Hand Method and other techniques using rangoli gun.

![fig.1](https://user-images.githubusercontent.com/46894997/52060982-5bad1200-2593-11e9-86fc-49aba3c19dc6.jpg)

_FIG.1_

This is the common method used by people to draw rangoli. They fill the gun with rangoli powder and from opening they drop rangoli powder and prepare a free-handed rangoli. 
The most traditional part is using hand. They are two techniques followed while drawing with hand.
* Dots

They are placing dots in a combination according to the size of rangoli and they start joining those dots to form a rangoli design.
* Free-hand drawing

The second method is by doing free hand drawing with hand using rangoli powder.
These methods are not easy and it requires some practice and skills to do a perfect rangoli design. So, we can use technology and prepare automated rangoli drawing machine.

***Disadvantages:***
* Time consuming method
* You should be an expert in drawing it.

***Advantages:***
* We can draw any kind of design as we wish
* We can any number of colours.
* We need not store rangoli powder.

## 2. Drawing Rangoli using XY-PLOTTER

![fig 2](https://user-images.githubusercontent.com/46894997/52061332-0fae9d00-2594-11e9-8402-ea64aeca91d2.jpg)

_FIG.2_

The machine works by using the X and Y axis as its main axis. A powder releasing gun is considered as a point and with the help of X and Y co-ordinates the machine will move and drop the rangoli powder at the desired point. So continuous drop of powder at points will create the required rangoli design.

The XY-plotter is controlled by a programmed arduino board. This method can be used to draw any design but the only constrain is it can be used to draw design in a fixed area and to draw large rangoli we need to build completely a new kind of device.

***Advantages:***
* It can create any deign as per the input.
* It can be error free.
* Reduces the time taken in drawing the design.

***Disadvantages***
* We need to store the rangoli powder.
* It can draw design of fixed dimensions.
* We cannot add colours if it is a complicated design.
* The machine might not be portable.


## 3) Rangoli Drawing BOT 

![fig 3](https://user-images.githubusercontent.com/46894997/52061252-e7bf3980-2593-11e9-8310-870b89e18c2f.jpg)

_FIG.3_

The aim of this rangoli drawing bot is to draw simple shapes on the floor.In this robot for drawing simple shapes arduino codes are written for the given shapes accordingly which enables the robot to draw a rangoli of the given shape by taking care of where to and where not to drop the rangoli powder.

The power dropping device is controlled by a servo motor which regulates the opening of the valves of dropping gun for making a proper design.A vibrator is installed with the funnels for the continuous movement of the rangoli powder. A camera is placed above the bot which captures video and sends the frames to the computer,the computer processes the frames and guides the robot in aligning itself accordingly.Camera takes the image of the two patches of different colour on the bot and compares their centroid so that robot can be made parallel to the lines drawn and thus can be aligned properly.The bot can only draw simple shapes ,it can't draw complicated shapes.

The various components used for the construction of the bot were Arduino UNO,H-bridge L298,battery,caster wheel,robot mount DC motors and servo motor.

***Advantages***
* Can draw design of any size
* Can draw any kind of design.
* Can draw the design in less time.
* Machine is Portable

***Disadvantages***
* Difficult to instruct the path of the robot.
* We cannot store large amount of colour.
* We cannot store more colours.
* Difficult to designs if the lines are close in distance.

## 4) CNC- Machining

CNC machinig is a process in which the machine makes movement based on the pre-programmed computer software input from the computer. This machine has vast applications and it is major manufacturing process. So, when the machine is activated then the programme will instruct the machine in making its movements.
In CNC machining, movement is usually directed across X and Y axes. The tool, in turn, is positioned and guided via stepper or servo motors, which replicate exact movements as determined by the G-code. [17]

![cnc](https://user-images.githubusercontent.com/46894997/52139569-81f7ae00-2676-11e9-9747-fd5d62e93e65.jpg)

**The CNC machine can be applied in various fields:**

* Embroidery machines
* Wood routers
* Turret punchers
* Wire-bending machines
* Foam cutters
* Laser cutters
* Cylindrical grinders
* 3D printers
* Glass cutters

***Advantages:***
* It is able to draw any kind of deign.
* Easy to take input from the user.
* It can be applied in different ways.
* It will be able to draw even complicated designs if the lines are close in distance.

***Disadvantages:***
* We need to know basics of programming or having basic computer knowledge to operate the machine.
* Machine might not be portable.


## 5) Robotic Rangoli drawing

![fig4](https://user-images.githubusercontent.com/46894997/52061134-aaf34280-2593-11e9-832e-09f128af7a17.jpg)
_FIG.4_

The robotic arm was fixed with powder dropping gun and it is mounted on a base. So, when the design is uploaded the robotic arm moves in the required direction and drops the rangoli.

***Advantages:***
* It is Portable.
* It can draw the designs with curves easily.

***Disadvantages***
* The machine cant draw all kinds of designs.
* The machine is stationary
* The machine cannot fill colours. 


## **DIY Projects Related to Project**

### **Robotic Arm Joint**

A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm, the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.

The arm consists of varoius components such as Arduino UNO,servo motors,cardboards,potentiometer,power supply and capacitors.All the individual components are to be locked by servo motors thus they act as the robotic joints in the robotic arm while the Arduino UNO is used to control the servo motors.In this arm low torque servo motors are used for picking light weight objects.

This Arduino Robotic Arm can be controlled by four Potentiometer attached to it, each potentiometer is used to control each servo. You can move these servos by rotating the pots to pick some object, with some practice you can easily pick and move the object from one place to another.Thus this can also be used for holding the rangoli nozzle whose opening and closing can be controlled by the servo motors. [7]

![robotic arm joint](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS5bgdWm_Xzc6Ta0ypwNe7-ptrN9b-LbTUrDTzPvTqDsg9zLuoBLg)


## **PRE-REQUISITES about the components we are using**
The various components needed for our project are Arduino mega,cable,IR sensor,DC motor,channel relay,potentiometer,breadboard 440 pts,servo motor,stepper motor,stepper motor driver,wires etc.Some of the components are described below:
### **1. DC Motor** 
A DC motor is a rotary electrical machine which converts electrical energy into mechanical energy.

### **1.1. Working Principle Of DC Motor**
The principle of working of a DC motor is that whenever a current carrying conductor is placed in a magnetic field ,it experience a mechanical force.The direction of this force is given by Fleming's Left Hand Rule.

![dc](https://www.elprocus.com/wp-content/uploads/2013/10/How-Brushless-DC-Motors-Work.png)

fig. [8]

### **1.2. Construction of DC Motor**
A DC motor is constructed with various components like stator,rotor,yoke,brushes,poles,armature windings,commutator and field windings.
A stator is the static part of the DC machine that houses the field windings and receives the supply while rotor is the rotating part of the DC machine that brings about the mechanical rotations.All the above mentioned parts put together make up the total construction of DC motor.

![DC MOTOR PARTS](https://www.electrical4u.com/wp-content/uploads/dc-motor-parts.jpg)



### **2. Servo Motor**

A servo motor is an electrical device which can push or rotate an object with great precision. If you want to rotate and object at some specific angles or distance, then you use servo motor. It is just made up of simple motor which run through servo mechanism.If motor is used is DC powered then it is called DC servo motor, and if it is AC powered motor then it is called AC servo motor. We can get a very high torque servo motor in a small and light weight packages.

![sevo motor](http://www.shopathomes.co/1016-large_default/s3003-servo-motor.jpg)

fig.[9]

### **2.1. Working Principle Of Servo Motor**

The Servo Motor basically consists of a DC Motor, a Gear system, a position sensor and a control circuit. The DC motors get powered from a battery and run at high speed and low torque. The Gear and shaft assembly connected to the DC motors lower this speed into sufficient speed and higher torque. The position sensor senses the position of the shaft from its definite position and feeds the information to the control circuit. The control circuit accordingly decodes the signals from the position sensor and compares the actual position of the motors with the desired position and accordingly controls the direction of rotation of the DC motor to get the required position. The Servo Motor generally requires DC supply of 4.8 V to 6 V.

### **3.Stepper Motor**
A stepper motor is a brushless,synchronous electro mechanical device which converts electrical power into mechanical power and can divide a full rotation into an expansive number of steps. It's position can be controlled accurately without any feedback mechanism, as long as the motor is carefully sized to the application. Stepper motors are similar to switched reluctance motors. [14]

![Stepper Motor](https://www.electricaltechnology.org/wp-content/uploads/2016/12/Stepper-motor-winding-300x243.jpg)

fig.[10]

### **3.1. Working Principle Of Stepper Motor**
The operation of this motor works on the principle that unlike poles attract each other and like poles repel each other. When the stator windings are excited with a DC supply, it produces magnetic flux and establishes the North and South poles. Due to the force of attraction and repulsion between permanent magnet rotor poles and stator poles, the rotor starts moving up to the position for which pulses are given to the stator. [15] [16]

![stepper motor diagram](https://qph.fs.quoracdn.net/main-qimg-73cef85fae6164ebb40e5fe38f0bc680)
fig.[11]

### **4.IR Sensor**
An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These sensors measure only infrared radiation,rather than emitting it that is called as a passive IR sensor.All objects radiate some infrared radiations which are not visible to human eye thus these sensor can detect those radiations easily. [5]
### **4.1.Types of IR Sensor**
Infrared sensors can be passive or active. Passive infrared sensors are basically Infrared detectors. Passive infrared sensors do not use any infrared source and detects energy emitted by obstacles in the field of view. They are of two types: quantum and thermal. Thermal infrared sensors use infrared energy as the source of heat and are independent of wavelength. Thermocouples, pyroelectric detectors and bolometers are the common types of thermal infrared detectors.

Quantum type infrared detectors offer higher detection performance and are faster than thermal type infrared detectors. The photosensitivity of quantum type detectors is wavelength dependent. Quantum type detectors are further classified into two types: intrinsic and extrinsic types. Intrinsic type quantum detectors are photoconductive cells and photovoltaic cells.

Active infrared sensors consist of two elements: infrared source and infrared detector. Infrared sources include an LED or infrared laser diode. Infrared detectors include photodiodes or phototransistors. The energy emitted by the infrared source is reflected by an object and falls on the infrared detector. [5]

### **4.2.Principle of working of IR sensor**

An IR sensor consists of an IR LED and an IR photodiode; together they are called as Photo – Coupler or Opto – Coupler.

![ir sensor](https://qph.fs.quoracdn.net/main-qimg-bc230e20a836dd7e74fe2aeea78798fe.webp)

  

When the IR transmitter emits radiation, it reaches the object and some of the radiation reflects back to the IR receiver. Based on the intensity of the reception by the IR receiver, the output of the sensor is defined.
### **IR Sensor Circuit**
It consists of an IR LED, a photodiode, a potentiometer, an IC Operational amplifier and an LED.

IR LED emits infrared light. The Photodiode detects the infrared light. An IC Op–Amp is used as a voltage comparator. The potentiometer is used to calibrate the output of the sensor according to the requirement.

When the light emitted by the IR LED is incident on the photodiode after hitting an object, the resistance of the photodiode falls down from a huge value. One of the input of the op–amp is at threshold value set by the potentiometer. The other input to the op-amp is from the photodiode’s series resistor. When the incident radiation is more on the photodiode, the voltage drop across the series resistor will be high. In the IC, both the threshold voltage and the voltage across the series resistor are compared. If the voltage across the resistor series to photodiode is greater than that of the threshold voltage, the output of the IC Op–Amp is high. As the output of the IC is connected to an LED, it lightens up. The threshold voltage can be adjusted by adjusting the potentiometer depending on the environmental conditions.

The positioning of the IR LED and the IR Receiver is an important factor. When the IR LED is held directly in front of the IR receiver, this setup is called Direct Incidence. In this case, almost the entire radiation from the IR LED will fall on the IR receiver. Hence there is a line of sight communication between the infrared transmitter and the receiver. If an object falls in this line, it obstructs the radiation from reaching the receiver either by reflecting the radiation or absorbing the radiation. [5]

![IR SENSOR CIRCUIT](https://www.elprocus.com/wp-content/uploads/2015/01/IR-sensor-circuit-diagram-400x250.jpg)
fig. [6]
### **5. Breadboard**
A breadboard is a construction base for prototyping of electronics.A modern solderless breadboard socket consists of a perforated block of plastic with numerous tin plated phosphor bronze or nickel silver alloy spring clips under the perforations. The clips are often called tie points or contact points.

![breadboard](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Beginning.jpg/220px-Beginning.jpg)
fig,[12]

### **6.Jumper Wires**
Jumper wires are conducting wires which are used to establish an electrical connection between two points in a circuit.The main purpose of these wires is to modify a circuit or to diagnose problem in a circuit.

### **The Cost Estimated for Our Project**

The rough cost estimation of our project is around 4000 Rs including all the components of arduino kit.


### References:
1. https://www.google.com/search?q=xy+plotter+rangoli+machine&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjuhsSahYvgAhWDvI8KHeZ_CEcQ_AUIDigB&biw=1536&bih=750#imgrc=XYpk090cEaz06M:

2. https://www.google.com/search?q=rangoli+making+bot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiSn5qH2o3gAhVUaCsKHRUqD5gQ_AUIDygC&biw=1536&bih=750#imgrc=c_fL2FYmhChrIM:

3. https://www.youtube.com/watch?v=b425VXnXYhY 

4. https://www.google.com/search?q=rangoli+gun&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjl3JydnI_gAhXQbisKHWcHDE0Q_AUIDygC&biw=1536&bih=706&dpr=1.25#imgrc=l5-31DoE5in9ZM:

5. https://www.electronicshub.org/ir-sensor/

6. https://www.elprocus.com/wp-content/uploads/2015/01/IR-sensor-circuit-diagram-400x250.jpg

7. https://circuitdigest.com/microcontroller-projects/diy-arduino-robotic-arm-tutorial

8. https://www.elprocus.com/wp-content/uploads/2013/10/How-Brushless-DC-Motors-Work.png

9. https://www.electrical4u.com/wp-content/uploads/dc-motor-parts.jpg

10. http://www.shopathomes.co/1016-large_default/s3003-servo-motor.jpg

11. https://www.electricaltechnology.org/wp-content/uploads/2016/12/Stepper-motor-winding-300x243.jpg
 
12. https://qph.fs.quoracdn.net/main-qimg-73cef85fae6164ebb40e5fe38f0bc680

13. https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Beginning.jpg/220px-Beginning.jpg

14. https://www.elprocus.com/servo-motor/

15. https://www.electricaltechnology.org/2016/12/stepper-motor-construction-types-and-modes-of-operation.html

16. https://circuitdigest.com/article/servo-motor-basics

17. https://astromachineworks.com/what-is-cnc-machining/





