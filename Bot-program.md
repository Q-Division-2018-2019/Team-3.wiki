---------------------------------
### int lm1=10,lm2=15,rm1=20,rm2=25,in1=3,in2=4;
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
  if(Serial.available()>0)
----------------------------
{
-----------------
  data=Serial.read();
----------------
}
------------------------
else
---------------------------
{
----------------------------
  Serial.print("no connections available");
--------------------------
}
--------------------
if(data==0)
--------------------
{//move forward with sowing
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
else if(data==1)
--------------------------
{//backward movement with sowing
--------------------------
  digitalWrite(lm1,LOW);
--------------------------
  digitalWrite(lm2,HIGH);
------------------------
  digitalWrite(rm1,LOW);
-----------------------
  digitalWrite(lm2,HIGH);
---------------------------
  digitalWrite(in1,HIGH);
-------------------------
  digitalWrite(in2,LOW);
-----------------------
  }
-----------------------
  else if(data==2)
---------------------
{//turn left
--------------------------
  digitalWrite(lm1,LOW);
------------------------
  digitalWrite(lm2,LOW);
----------------------------
  digitalWrite(rm1,HIGH);
------------------------
  digitalWrite(lm2,LOW);
-----------------------
}
--------------------
else if(data==3)
-------------------
{
--------------
  //turn right
------------------
  digitalWrite(lm1,HIGH);
----------------------
  digitalWrite(lm2,LOW);
-------------------------
  digitalWrite(rm1,LOW);
--------------------------
  digitalWrite(lm2,LOW);
-------------------------
}
----------------------
else if(data==6)
---------------------
{//stop
---------------------
  digitalWrite(lm1,LOW);
-----------------------
  digitalWrite(lm2,LOW);
--------------------------
  digitalWrite(rm1,LOW);
-----------------------
  digitalWrite(lm2,LOW);
----------------------
}  
----------------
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
-------
 }
--------------

### Bluetooth App

![Screenshot (49)](https://user-images.githubusercontent.com/46929134/56646932-2d286a00-669e-11e9-9d43-9d6944e4db1a.png)
