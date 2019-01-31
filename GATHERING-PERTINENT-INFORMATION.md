# **GATHERING PERTINENT INFORMATION**

## **SOURCES**
  Blogs, technical websites, youtube.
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

## 2. Drawing Rangoli using XY-PLOTTER

![fig 2](https://user-images.githubusercontent.com/46894997/52061332-0fae9d00-2594-11e9-8402-ea64aeca91d2.jpg)

_FIG.2_

The machine works by using the X and Y axis as its main axis. A powder releasing gun is considered as a point and with the help of X and Y co-ordinates the machine will move and drop the rangoli powder at the desired point. So continuous drop of powder at points will create the required rangoli design.

The XY-plotter is controlled by a programmed arduino board. This method can be used to draw any design but the only constrain is it can be used to draw design in a fixed area and to draw large rangoli we need to build completely a new kind of device.

## 3) Rangoli Drawing BOT 

![fig 3](https://user-images.githubusercontent.com/46894997/52061252-e7bf3980-2593-11e9-8310-870b89e18c2f.jpg)

_FIG.3_

The BOT is attached with a powder dropping gun and is controlled using a stepper motor. The BOT moves in the path of the robot’s path. A camera is placed above the bot which captures video and sends the frames to the computer the computer processes the frames and guides the robot in aliening itself accordingly. The BOT will not be able to draw complicated designs and curves.

## 4) Robotic Rangoli drawing

![fig4](https://user-images.githubusercontent.com/46894997/52061134-aaf34280-2593-11e9-832e-09f128af7a17.jpg)
_FIG.4_

The robotic arm was fixed with powder dropping gun and it is mounted on a base. So, when the design is uploaded the robotic arm moves in the required direction and drops the rangoli.



## **The components needed for our project:**
### **1 Working Principle Of DC Motor**
A **DC Motor** is an electrical machine that converts direct current electrical energy into mechanical energy.The principle of working of a DC motor is that whenever a current carrying conductor is placed in a magnetic field ,it experience a mechanical force.The direction of this force is given by Fleming's Left Hand Rule.
### **1.1 Construction of DC Motor**
A DC motor is constructed with various components like stator,rotor,yoke,brushes,poles,armature windings,commutator and field windings.
A stator is the static part of the DC machine that houses the field windings and receives the supply while rotor is the rotating part of the DC machine that brings about the mechanical rotations.All the above mentioned parts put together make up the total construction of DC motor.
![DC MOTOR PARTS](https://www.electrical4u.com/wp-content/uploads/dc-motor-parts.jpg)

### **2. Servo Motor**

A servo motor is an electrical device which can push or rotate an object with great precision. If you want to rotate and object at some specific angles or distance, then you use servo motor. It is just made up of simple motor which run through servo mechanism.If motor is used is DC powered then it is called DC servo motor, and if it is AC powered motor then it is called AC servo motor. We can get a very high torque servo motor in a small and light weight packages.

### **2.1 Working Principle Of Servo Motor**

The Servo Motor basically consists of a DC Motor, a Gear system, a position sensor and a control circuit. The DC motors get powered from a battery and run at high speed and low torque. The Gear and shaft assembly connected to the DC motors lower this speed into sufficient speed and higher torque. The position sensor senses the position of the shaft from its definite position and feeds the information to the control circuit. The control circuit accordingly decodes the signals from the position sensor and compares the actual position of the motors with the desired position and accordingly controls the direction of rotation of the DC motor to get the required position. The Servo Motor generally requires DC supply of 4.8 V to 6 V.

### **3.Stepper Motor**
A stepper motor is a brushless,synchronous electro mechanical device which converts electrical power into mechanical power and can divide a full rotation into an expansive number of steps. It's position can be controlled accurately without any feedback mechanism, as long as the motor is carefully sized to the application. Stepper motors are similar to switched reluctance motors.
![Stepper Motor](https://www.electricaltechnology.org/wp-content/uploads/2016/12/Stepper-motor-winding-300x243.jpg)

### **3.1 Working Principle Of Stepper Motor**
The operation of this motor works on the principle that unlike poles attract each other and like poles repel each other. When the stator windings are excited with a DC supply, it produces magnetic flux and establishes the North and South poles. Due to the force of attraction and repulsion between permanent magnet rotor poles and stator poles, the rotor starts moving up to the position for which pulses are given to the stator.

### References:

1. https://www.google.com/search?q=xy+plotter+rangoli+machine&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjuhsSahYvgAhWDvI8KHeZ_CEcQ_AUIDigB&biw=1536&bih=750#imgrc=XYpk090cEaz06M:

2.https://www.google.com/search?q=rangoli+making+bot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiSn5qH2o3gAhVUaCsKHRUqD5gQ_AUIDygC&biw=1536&bih=750#imgrc=c_fL2FYmhChrIM:

3.https://www.youtube.com/watch?v=b425VXnXYhY 

4.https://www.google.com/search?q=rangoli+gun&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjl3JydnI_gAhXQbisKHWcHDE0Q_AUIDygC&biw=1536&bih=706&dpr=1.25#imgrc=l5-31DoE5in9ZM:





