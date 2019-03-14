# Functional Structure
![Screenshot (34)](https://user-images.githubusercontent.com/46929134/54380145-cd0ed300-46b0-11e9-801e-88b86f15cc16.png)

## Glass Box Representation
 ![Screenshot (31)](https://user-images.githubusercontent.com/46929134/54380324-270f9880-46b1-11e9-86ce-e5ed1ce0ad37.png)


 ## Component hierarchy
  ![Screenshot (35)](https://user-images.githubusercontent.com/46929134/54380434-7229ab80-46b1-11e9-88a4-b46f371fccce.png)

   
### Identified Subsystem List:

|SI NO|SUB SYSTEM NAME|
|-----|---------------|
|1|Power Supply Unit|
|2|Storing unit|
|3|Sowing Unit|
|4|Locomotory unit| 

### Sub System 1:Power Supply Unit

|           |            |Storing Unit|Sowing Unit|Locomotory unit|
|-----------|------------|-----------|---------------|-----------------|
|Power Supply Unit|Material|  0       | 0         |0|
|           |Data|   1        |   1          |1|              
|           |Energy|  1           |  1        |1|
|           |Spatial| 1       |  1      |1| 

### Explanation:From Power Supply Unit to  locomotory unit  there is transfer of material but transfer of material is not seen in sowing,i.e.,seeds.there is no transfer of data,energy power supply unit to sowing unit and locomotory unit.There is an spatial interaction between power supply and sowing unit.  
       
### Sub System 2:Storing Unit

|          |            |Power Supply Unit|Sowing Unit|Locomotary Unit|
|----------|------------|-----------------|---------------|-------------|
|Storing Unit|Material| 0       |  1         |1|
|           |Data|  0         |  1          |1|              
|           |Energy|0          | 1         |1|
|           |Spatial| 1       |1|1|    

### Explanation: There is no material interaction between sowing to power supply and locomotory unit.Here the data and energy  will flow from sowing to locomotory and power supply unit.   There is a spatial interaction between sowing unit with power supply and locomotory unit.

### Sub System 3:Sowing Unit

|          |            |Power Supply Unit|Storing Unit|Locomotory Unit|
|----------|------------|-----------------|---------------|---------------|
|Sowing Unit|Material| 0        |   0        |1|
|           |Data|   0      |        0     | 1|             
|           |Energy| 0             |  0        |1|
|           |Spatial|   1     |   1     |1|  

### Sub System 4:Locomotory Unit

|          |            |Power Supply Unit|Storing Unit|Sowing Unit|
|----------|------------|-----------------|---------------|---------------|
|Locomotory Unit|Material| 0        |   0        |0|
|           |Data|   0      |        0     | 0|             
|           |Energy| 0             |  0        |0|
|           |Spatial|   1     |   1     |1|  

### Explanation:There is a spatial interaction between locomotory and power supply unit.
    
