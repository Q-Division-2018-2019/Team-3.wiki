# Functional Structure

![screenshot 20](https://user-images.githubusercontent.com/46929134/52911369-fb271000-32c8-11e9-90c1-ed320dda92dd.png)

## Glass Box Representation
![screenshot 14](https://user-images.githubusercontent.com/46929134/52911417-8ef8dc00-32c9-11e9-8300-ad839676639a.png)

### Identified Subsystem List:

|SI NO|SUB SYSTEM NAME|
|-----|---------------|
|1|Power Supply Unit|
|2|Sowing Unit|
|3|Locomotory unit| 

### Sub System 1:Power Supply Unit

|           |            |Sowing Unit|Locomotory unit|
|-----------|------------|-----------|---------------|
|Power Supply Unit|Material|  1       | 1          |
|           |Data|   0        |   0          |              
|           |Energy|  0            |  0        |
|           |Spatial| 1       |  0      | 

### Explanation:From Power Supply Unit to sowing and locomotory unit  there is transfer of material ,i.e.,seeds.there is no transfer of data,energy power supply unit to sowing unit and locomotory unit.There is an spatial interaction between power supply and sowing unit.  
       
### Sub System 2:Sowing Unit

|          |            |Power Supply Unit|Locomotary Unit|
|----------|------------|-----------------|---------------|
|Sowing Unit|Material| 0       |  0         |
|           |Data|  1         |  1          |              
|           |Energy|1              | 1         |
|           |Spatial| 0       |1       |    

### Explanation: There is no data,material ,energy interaction   

### Sub System 3:Locomotory Unit

|          |            |Power Supply Unit|Sowing Unit|
|----------|------------|-----------------|---------------|
|Locomotory Unit|Material| 0        |   0        |
|           |Data|   0      |        0     |              
|           |Energy| 0             |  0        |
|           |Spatial|   1     |   0     |  

### Explanation:      




    
