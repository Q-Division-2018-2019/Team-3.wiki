# Functional Structure

![screenshot 20](https://user-images.githubusercontent.com/46929134/52911369-fb271000-32c8-11e9-90c1-ed320dda92dd.png)

## Glass Box Representation
 ![screenshot 23](https://user-images.githubusercontent.com/46929134/53743448-d930ae80-3ec0-11e9-9ec6-60e634f97c83.png)


## Component hierarchy

   ![screenshot 22](https://user-images.githubusercontent.com/46929134/52981928-d934a700-3408-11e9-8033-556d479f24f5.png)

### Identified Subsystem List:

|SI NO|SUB SYSTEM NAME|
|-----|---------------|
|1|Power Supply Unit|
|2|Sowing Unit|
|3|Locomotory unit| 

### Sub System 1:Power Supply Unit

|           |            |Sowing Unit|Locomotory unit|
|-----------|------------|-----------|---------------|
|Power Supply Unit|Material|  0       | 1          |
|           |Data|   0        |   0          |              
|           |Energy|  0            |  0        |
|           |Spatial| 1       |  1      | 

### Explanation:From Power Supply Unit to  locomotory unit  there is transfer of material but transfer of material is not seen in sowing,i.e.,seeds.there is no transfer of data,energy power supply unit to sowing unit and locomotory unit.There is an spatial interaction between power supply and sowing unit.  
       
### Sub System 2:Sowing Unit

|          |            |Power Supply Unit|Locomotary Unit|
|----------|------------|-----------------|---------------|
|Sowing Unit|Material| 0       |  0         |
|           |Data|  1         |  1          |              
|           |Energy|0          | 1         |
|           |Spatial| 1       |1|    

### Explanation: There is no material interaction between sowing to power supply and locomotory unit.Here the data and energy  will flow from sowing to locomotory and power supply unit.   There is a spatial interaction between sowing unit with power supply and locomotory unit.

### Sub System 3:Locomotory Unit

|          |            |Power Supply Unit|Sowing Unit|
|----------|------------|-----------------|---------------|
|Locomotory Unit|Material| 0        |   0        |
|           |Data|   0      |        0     |              
|           |Energy| 0             |  0        |
|           |Spatial|   1     |   1     |  

### Explanation:There is a spatial interaction between locomotory and power supply unit.
    
