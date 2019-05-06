# SOWING UNIT AND CONNECTIONS:

## Fabrication Plan:
### We have used two small funnels,two PVC Pipes(8 cm length and 2 cm diameter),two large U clamps and two small U clamps to build Sowing unit.Two small funnels are fixed to foam sheet by using glue,this arrangement is fixed below storing unit such that the funnel holes and storing box holes are collinear to the metallic base by nuts and bolts.
### Below funnel arrangement(below metallic base),two PVC pipes pipes are fixed such that the seeds from two funnels falls exactly to two PVC pipes ,through U clamps.thus we planned to sow two rows at a time. This completes sowing unit.

### Finally whole connection of the bot is made.We have used five DC motors,Four for locomotion and one for Sowing Unit,connections of these DC Motors is made by using Three 2 channel relay,an arduino,Bread board ,Bluetooth Module and Connecting wires.
### This completes SPRINT 4.

## Interaction aspect details:
### There is a spatial interaction between sowing,storing,dispensing and locomotory unit.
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
  else if(data=='3')
---------------------
{//turn right
--------------------------
  digitalWrite(rm1,LOW);
------------------------
  digitalWrite(rm2,LOW);
----------------------------
  digitalWrite(lm1,LOW);
------------------------
  digitalWrite(lm2,HIGH);
-----------------------
digitalWrite(in1,LOW);
----------------------
digitalWrite(in2,LOW);
---------------------
digitalWrite(22,LOW);
------------------------
digitalWrite(24,LOW);
-----------------
}
--------------------
else if(data=='2')
-------------------
{
--------------
  //turn right
------------------
  digitalWrite(rm1,LOW);
----------------------
  digitalWrite(rm2,HIGH);
-------------------------
  digitalWrite(lm1,LOW);
--------------------------
  digitalWrite(lm2,LOW);
-------------------------
digitalWrite(22,LOW);
----------------------
digitalWrite(24,LOW);
-------------------------
}
----------------------
else if(data=='6')
---------------------
{//stop
--------------
   digitalWrite(lm1,LOW);
----------------------
  digitalWrite(lm2,LOW);
-------------------------
  digitalWrite(rm1,LOW);
--------------------------
  digitalWrite(rm2,LOW);
-------------------------
digitalWrite(in1,LOW);
----------------------
digitalWrite(in2,LOW);
----------------------
digitalWrite(22,LOW);
----------------------
digitalWrite(24,LOW);
-------------------------
}
---------------
 if(data=='5')
---------------------
{//move backward
--------------------
digitalWrite(lm1,HIGH);
----------------------
  digitalWrite(lm2,LOW);
-------------------------
  digitalWrite(rm1,HIGH);
--------------------------
  digitalWrite(rm2,LOW);
-------------------------
digitalWrite(in1,LOW);
----------------------
digitalWrite(in2,LOW);
-------------------------
digitalWrite(22,LOW);
----------------------
digitalWrite(24,LOW);
-------------------------
}

--------------------
else if(data=='4')
-------------------
 {//forward movement
---------------------------
  digitalWrite(lm1,LOW);
----------------------
  digitalWrite(lm2,HIGH);
-------------------------
  digitalWrite(rm1,LOW);
--------------------------
  digitalWrite(rm2,HIGH);
-------------------------
digitalWrite(in1,LOW);
----------------------
digitalWrite(in2,LOW);
----------------------------
digitalWrite(22,LOW);
----------------------
digitalWrite(24,LOW);
-------------------------
}
-----------------------
  }
-------------------------
 }
--------------

## Built subsystem photo:

### Sowing Unit
![sowing](https://user-images.githubusercontent.com/46929134/57197387-3cec5c00-6f84-11e9-974a-d4b4fb3af031.jpg)

### Connections

![IMG-20190505-WA0047](https://user-images.githubusercontent.com/46929134/57197419-b84e0d80-6f84-11e9-856a-6119566d31a4.jpg)
## Testing phase
We tested the assembly working with the input program.