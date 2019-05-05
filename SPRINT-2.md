# SPRINT-1
## Y-AXIS

## FABRICATION
* 8-mm foam sheet
* c-channel
* 12-mm steel rods
* BOLTS and NUTS
* Metal Sheet
* Stepper Motor
* Rack and Pinion
* L298N motor driver

## INTERACTION ASPECTS AND DETAILS

### ENERGY INTERACTION
* The stepper motor was supplied with 12V power from the motor driver
* the motor driver was supplied with 12V power.

### DATA INTERACTION
* The stepper motor was sent data from Arduino about the required movement and to control.
* The input was given from MIT app we have built.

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
![sprint-2](https://user-images.githubusercontent.com/46894997/57193471-f8979680-6f58-11e9-994f-6ddd8ff2989f.jpeg)