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
  //turn right
------------------
  digitalWrite(lm1,LOW);
----------------------
  digitalWrite(lm2,LOW);
-------------------------
  digitalWrite(rm1,LOW);
--------------------------
  digitalWrite(rm2,LOW);
-------------------------

digitalWrite(22,LOW);
----------------------
digitalWrite(24,LOW);
-------------------------


 

---------------
 if(data==4)
---------------------
{//move forward
------------------
  digitalWrite(lm1,HIGH);
------------------------
  digitalWrite(lm2,LOW);
-----------------------
  digitalWrite(rm1,HIGH);
------------------------
  digitalWrite(lm2,LOW);
------------------------
}
--------------------
else if(data==5)
-------------------
 {//backward movement
---------------------------
  digitalWrite(lm1,LOW);
--------------------------
  digitalWrite(lm2,HIGH);
----------------------------
  digitalWrite(rm1,LOW);
-------------------------
  digitalWrite(lm2,HIGH);
----------------------------
  }
-------------------------
 }
--------------

### Bluetooth App

![Screenshot (49)](https://user-images.githubusercontent.com/46929134/56646932-2d286a00-669e-11e9-9d43-9d6944e4db1a.png)
