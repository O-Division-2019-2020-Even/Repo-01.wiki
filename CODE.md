# Program:

## Pseudo code to run DC and Servo motors together:

#include <Servo.h> 

int servoPin = 8; 

Servo Servo1; 

void setup() {
 
  
   Servo1.attach(servoPin);

   Serial.begin(9600);

  // select the pins(which should show the output).

  pinMode(2,OUTPUT);

  pinMode(3,OUTPUT);

  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

  
  //to move the system into desired direction.
 

}

void loop(){ 

   // Make servo go to 0 degrees 
   Servo1.write(0); 

   
   digitalWrite(2,HIGH);

  digitalWrite(3,LOW); 

  digitalWrite(4,HIGH); 

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW); 

  digitalWrite(11,HIGH); 

  digitalWrite(12,LOW);

  delay(3000); // for the duration of 3 seconds.

    
   // Make servo go to 90 degrees 
   Servo1.write(90); 



   digitalWrite(2,LOW);

  digitalWrite(3,HIGH); 

  digitalWrite(4,LOW); 

  digitalWrite(5,HIGH);

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH); 

  digitalWrite(11,LOW); 

  digitalWrite(12,HIGH);

  delay(3000); // for the duration of 3 seconds.

   // Make servo go to 180 degrees 

   //Servo1.write(180); 

   //delay(3000); 

}

## Code for Tune 1:

#include <Servo.h> 


int servoPin = 8; 

int servoPin = 10;


Servo Servo1; 

void setup() { 

  
   Servo1.attach(servoPin);

   Serial.begin(9600);

  // select the pins(which should show the output).

  pinMode(2,OUTPUT);

  pinMode(3,OUTPUT);

  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

  
  //to move the system into desired direction.

 
}
void loop(){ 

   // Make servo go to 0 degrees 

   Servo1.write(0); 

   Servo2.write(0);


   
   digitalWrite(2,HIGH);

  digitalWrite(3,LOW); 

  digitalWrite(4,HIGH); 

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW); 

  digitalWrite(11,HIGH); 

  digitalWrite(12,LOW);

  delay(1000); // for the duration of 3 seconds.


  digitalWrite(2,HIGH);

  digitalWrite(3,LOW); 

  digitalWrite(4,HIGH); 

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW); 

  digitalWrite(11,HIGH); 

  digitalWrite(12,LOW);

  delay(1000);

  Servo1.write(90); 

  Servo2.write(90);

    
   // Make servo go to 90 degrees 

  Servo1.write(90); 

  Servo2.write(90);
   
  Servo1.write(0); 

   Servo2.write(0);  


digitalWrite(2,HIGH);

  digitalWrite(3,LOW); 

  digitalWrite(4,HIGH); 

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW); 

  digitalWrite(11,HIGH); 

  digitalWrite(12,LOW);

  delay(1000);

 Servo1.write(90); 

  Servo2.write(90);

    Servo1.write(0); 

   Servo2.write(0);  



   digitalWrite(2,LOW);

  digitalWrite(3,HIGH); 

  digitalWrite(4,LOW); 

  digitalWrite(5,HIGH);

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH); 

  digitalWrite(11,LOW); 

  digitalWrite(12,HIGH);

  delay(1000); // for the duration of 3 seconds.

   // Make servo go to 180 degrees 

  Servo1.write(90); 

  Servo2.write(90);

    Servo1.write(0); 

   Servo2.write(0);  


}