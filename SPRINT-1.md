# Locomotory unit

## Fabrication Plan

  ###  A mettalic base(chessi) of 17 *28 dimension was taken,to which the holes of particular dimension was drilled at particular places,through which nuts and bolts were fixed.Nuts and bolts were fixed with motor clamps to hold DC motors.We have attached 4 fibre wheels (10 *2 cm dimensions) to 4 DC motors respectively,then connections were made.Thus the sprint1 is completed. 

## Interaction aspect details:
### There is a spatial interaction between locomotory system with diggging,covering,sowing,storing unit.There is a data interaction i.e.,we are controlling locomotion through MIT app.

## Program:
------------------------------
int lm1=44,lm2=42,rm1=12,rm2=11;
----------------------------

void setup() {
-----------------------------------
  // put your setup code here, to run once:
------------------------------
pinMode(lm1,OUTPUT);
-----------------------------
pinMode(lm2,OUTPUT);
-------------------------------
pinMode(rm1,OUTPUT);
------------------------------
pinMode(rm2,OUTPUT);
------------------------------
Serial.begin(9600);
-------------------------------
}
-------------------------------

void loop() 
--------------------------------
{
  -------------------------

  
{//turn left
-------------------------------
  digitalWrite(lm1,LOW);
-------------------------------
  digitalWrite(lm2,LOW);
---------------------------------
  digitalWrite(rm1,HIGH);
------------------------------
  digitalWrite(lm2,LOW);
--------------------------------
}
-----------------------------
else 
-------------------------------
{
--------------------------------
  //turn right
-------------------------------
  digitalWrite(lm1,HIGH);
---------------------------------
  digitalWrite(lm2,LOW);
--------------------------------
  digitalWrite(rm1,LOW);
-------------------------------
  digitalWrite(lm2,LOW);
------------------------------
}
-------------------------
else 
---------------------------
{//stop
--------------------------------
  digitalWrite(lm1,LOW);
-------------------------------
  digitalWrite(lm2,LOW);
------------------------------
  digitalWrite(rm1,LOW);
--------------------------------
  digitalWrite(rm2,LOW);
-----------------------------
}  
--------------------------
 else
-----------------------------
{//move forward
------------------------------
  digitalWrite(lm1,HIGH);
-------------------------------
  digitalWrite(lm2,LOW);
--------------------------------
  digitalWrite(rm1,HIGH);
-------------------------------
  digitalWrite(rm2,LOW);
--------------------------------
}
-----------------------------
else 
--------------------------
 {//backward movement
---------------------------
  digitalWrite(lm1,LOW);
--------------------------------
  digitalWrite(lm2,HIGH);
----------------------------------
  digitalWrite(rm1,LOW);
-------------------------------
  digitalWrite(rm2,HIGH);
------------------------------
  }
----------------------------
 }
----------------------------------------

## Built subsystem photo:
![WhatsApp Image 2019-05-01 at 11 53 45 AM](https://user-images.githubusercontent.com/46929134/57017015-d50fdb80-6c3a-11e9-9853-32915f8ed57e.jpeg)

## Testing phase:
### We tested the individual working of dc motors attached to the chassy.
 ### we have first checked all DC motors whether they are working or not .then we connected 2 channel relay to four DC motors,and connected with arduino and made it run,it worked successfully.
### Thus we completed with sprint 1.
   
   
  
 