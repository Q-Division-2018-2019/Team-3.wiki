# Functional Structure
 ![Screenshot (56)](https://user-images.githubusercontent.com/46929134/57006637-ed163980-6bff-11e9-891f-a18b8959502f.png) 
## Glass Box Representation
 ![Screenshot (56)](https://user-images.githubusercontent.com/46929134/57006637-ed163980-6bff-11e9-891f-a18b8959502f.png)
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

### Explanation:There is a data,energy and spatial interaction between power supply unit with storing,sowing and locomotory units.  
       
### Sub System 2:Storing Unit

|          |            |Power Supply Unit|Sowing Unit|Locomotary Unit|
|----------|------------|-----------------|---------------|-------------|
|Storing Unit|Material| 0       |  1         |1|
|           |Data|  0         |  1          |1|              
|           |Energy|0          | 1         |1|
|           |Spatial| 1       |1|1|    

### Explanation: There is a material,data and interaction between storing unit with sowing and locomotory unit.there is an spatial interaction between all the subsystems.  

### Sub System 3:Sowing Unit

|          |            |Power Supply Unit|Storing Unit|Locomotory Unit|
|----------|------------|-----------------|---------------|---------------|
|Sowing Unit|Material| 0        |   0        |1|
|           |Data|   0      |        0     | 1|             
|           |Energy| 0             |  0        |1|
|           |Spatial|   1     |   1     |1|  

### Explanation:there is a material,data and energy interaction between the subsystems sowing unit and locomotory unit.
There is a spatial intaraction between all the subsystems. 

### Sub System 4:Locomotory Unit

|          |            |Power Supply Unit|Storing Unit|Sowing Unit|
|----------|------------|-----------------|---------------|---------------|
|Locomotory Unit|Material| 0        |   0        |0|
|           |Data|   0      |        0     | 0|             
|           |Energy| 0             |  0        |0|
|           |Spatial|   1     |   1     |1|  

 ### Explanation: There is a spatial intaraction between all the subsystems. 

