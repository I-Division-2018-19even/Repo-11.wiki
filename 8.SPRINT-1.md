# Sprint-1
## x-axis and dropper
## FABRICATION SYSTEM
* 12 mm steel rods
* NUTS and BOLTS
* Acrylic sheets  according to 3D design
* foam sheet for dropper
* Servo Motor
* Motor Stand
* Stepper Motor
* L298N motor driver
* Rack and Pinion
* Metal Sheet

## INTERACTION ASPECT DETAILS
### ENERGY INTERACTION
* The stepper motor had to be given 12v supply from the motor driver. 
*  the servo required 5v power supply from the Arduino.

### DATA INTERACTION
* The motor had to be guided by set of instruction from the Arduino.
* The servo motor was given instruction about when to open the dropper.

## PROGRAM

int a=4;
int b=5;
int c=6;
int d=7;

#include<Servo.h>
Servo myservo;
int pos=0;



void setup()
 {
  pinMode(a, OUTPUT);

  pinMode(b, OUTPUT);

  pinMode(c, OUTPUT);

  pinMode(d, OUTPUT);

  myservo.attach(3);
}

void loop()

 {

   for (pos = 90; pos >= 0; pos -= 1)

 { 

     myservo.write(pos);            
    delay(5); 

   }

  digitalWrite(a,LOW);

  digitalWrite(b, LOW);

  digitalWrite(c, LOW);

  digitalWrite(d, HIGH);

  delay(5);

  digitalWrite(a, LOW);

  digitalWrite(b, LOW);

  digitalWrite(c, HIGH);

  digitalWrite(d, LOW);

  delay(5);

  digitalWrite(a, LOW);

  digitalWrite(b, HIGH);

  digitalWrite(c, LOW);

  digitalWrite(d, LOW);

  delay(5);

  digitalWrite(a, HIGH);

  digitalWrite(b, LOW);

  digitalWrite(c, LOW);

  digitalWrite(d, LOW);

  delay(5);  

   for (pos = 0; pos <= 90; pos += 1)

 {

    myservo.write(pos);             
    delay(15);                      
  }

}

## BUILT SUB-SYSTEM PHOTO
![XndDropper](https://user-images.githubusercontent.com/46894997/57193270-def54f80-6f56-11e9-9721-3520137a5d05.jpeg)




