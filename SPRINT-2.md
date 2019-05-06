# Storing and Dispensing unit:
## Fabrication Plan
  
   ### We have planned to build box for storing purpose.Five foam sheets are taken(4-8 mm thick,10 *10 cm and 1-10 mm thick,10 *10 cm),two holes of particular dimensions are drilled in one foam sheet of 10 mm thick,then all five are attached in the form of box by using hot glue and clamps.this box is fixed to metallic base with the help of four nuts and bolts(M4,100 mm length),this completes Storing unit.

  ### We have planned gear mechanism for dispensing of seeds.Two gears are taken of same dimensions,acrylic sheet of 5 mm thickness containing two holes of particular dimensions is attaches to one gear by using hot glue,that gear is fixed below the storing unit through M6,50 mm length nut and bolt.Another gear is fixed in contact with first gear by using DC motor shaft which is fixed to metallic base.DC motor helps in rotating gears. 
### When the holes of storing unit coincides with holes of gear which is below that box,seed dispensing takes place.This completes dispensing unit.
### Thus SPRINT 2 is completed.

## Interaction aspect details:


### There is a spatial interaction between storing and dispensing unit with all other subsystems.Energy interaction exists between storing and dispensing unit and also with locomotory and sowing unit.

## Program:
---------------------------------
### int lm1=44,lm2=42,rm1=12,rm2=11,in1=52,in2=50;
------------------------------
char data;
----------------------
void setup()
-----------------
 {
------------------
  pinMode(lm1,OUTPUT);
--------------------
  pinMode(lm2,OUTPUT);
---------------------
  pinMode(rm1,OUTPUT);
----------------------
  pinMode(rm2,OUTPUT);
----------------------
  pinMode(in1,OUTPUT);
----------------------
  pinMode(in2,OUTPUT);
-----------------------
   Serial.begin(9600);
--------------------
}
-------------
void loop()
----------------- 
{
 ------------------------ 
  if(Serial.available())
----------------------------
{
-----------------
  data=Serial.read();
----------------
Serial.print(data);
--------------------
}
--------------------
if(data=='1')
--------------------
{//move backward with sowing
---------------------------
  digitalWrite(lm1,HIGH);
---------------------------
  digitalWrite(lm2,LOW);
---------------------------
  digitalWrite(rm1,HIGH);
--------------------------
  digitalWrite(lm2,LOW);
-----------------------
  digitalWrite(in1,HIGH);
----------------------------
  digitalWrite(in2,LOW);
--------------------------
}
---------------------------
else if(data=='0')
--------------------------
{//forward movement with sowing
--------------------------
  digitalWrite(in1,HIGH);
--------------------------
  digitalWrite(in2,LOW);
------------------------
  digitalWrite(22,HIGH);
-----------------------
  digitalWrite(24,LOW);
---------------------------
  digitalWrite(in1,HIGH);
-------------------------
  digitalWrite(in2,LOW);
-----------------------
while(data=='0')
-------------------
{
----------------------
 digitalWrite(lm1,LOW);
------------------
digitalWrite(lm2,HIGH);
------------------------
digitalWrite(rm1,LOW);
----------------------
digitalWrite(rm2,HIGH);
--------------------
delay(1000);
----------------
if(Serial.available())
--------------------
data=Serial.read();
-----------------------
}
---------------------------
  }
-----------------------
}
-----------------------------




## Built subsystem photo:
![storing](https://user-images.githubusercontent.com/46929134/57187461-ca8c6500-6f0c-11e9-9656-16d599627134.jpg)

![IMG-20190505-WA0046](https://user-images.githubusercontent.com/46929134/57196813-39ee6d00-6f7e-11e9-9dba-06600b7f1d0e.jpg)
## Testing phase
We tested the holes coinciding or not and the gears working.

