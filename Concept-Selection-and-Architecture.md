![glass box 2](https://user-images.githubusercontent.com/47131088/52997785-85957e00-3447-11e9-93a9-2034ea247740.png)

## Identified Sub System List: 

| SL.NO |    Sub System Name   |
|-------|----------------------|
|1.     | Shoe Identification  |                  
|2.     | Shoe Cleaning        |
|3.     | Polishing the shoe   |
|4.     | Dispense the shoe    |


### Subsystem 1
|                     |Subsystem 1|           |            |
|---------------------|-----------|----------|------------|
|                     |Subsystem 2|Subsystem 3|Subsystem 4|
|Energy Interaction   |    Yes    |   no      |     no      |
|Material Interaction |    yes    |   yes      |    no      |
|Data Interaction     |     no    |   no       |     no     |
|Spatial Interaction  |     no    |    yes      |    no       |

**Explanation:**
There is a energy interaction between subsystem 1 and 2 because after the shoe is sensed and the sensor gets activated the cleaning process should start for which energy should be transmitted and there is also material interaction since the shoe that is sensed in the subsystem 1 should be transferred to subsystem 2 for cleaning process.There is a material interaction between subsystem 1 and 3 because Shoe polish(liquid) that is filled by the user after getting the notification should be loaded to the brush for polishing process and  there is a spatial interaction between subsystem 1 and 3 because the shoe polish(liquid) must be transferred  for polishing process by so means like pipe etc. 





### Sub system 2

|                     |Subsystem 2|          |            |
|---------------------|-----------|----------|------------|
|                     |Subsystem 1|Subsystem 3|Subsystem 4|
|Energy Interaction   |  yes        |    yes    |   no        |
|Material Interaction |   yes       |    yes     |    no       |
|Data Interaction     |   no        |    no       |    no       |
|Spatial Interaction  |   no        |    no       |  no         |

**Explanation:**
There is a energy interaction between subsystem 2 and 3 because after the cleaning process of the shoe is completed polishing process should start for which energy(electrical) should be transmitted.there is a material interaction between subsystem 2 and 3 because after the cleaning of the shoe, the shoe should be transferred for polishing process from subsystem 2 to 3 .There is a energy interaction between subsystem 1 and 2 because after the shoe is sensed and the sensor gets activated the cleaning process should start for which energy should be transmitted and there is also material interaction since the shoe that is sensed in the subsystem 1 should be transferred to subsystem 2 for cleaning process 


### Subsystem 3

|                     |Subsystem 3|           |           |
|---------------------|-----------|---------- |-----------|
|                     |Subsystem 1|Subsystem 2|Subsystem 4|
|Energy Interaction   |     no      |      yes    |    yes       |
|Material Interaction |      yes     |    yes       |    yes       |
|Data Interaction     |     no      |     no      |    yes       |
|Spatial Interaction  |      yes     |    no       |   no        |

**Explanation:**
There is a energy interaction between subsystem 3 and 4 because after the shoe is polished the notifier should notify the user that polishing process is completed so energy is transferred to switch on the notifier. there is a material interaction between between subsystem 3 and 4 because the shoe that is polished should be dispensed.there is a data interaction between subsystem 3 and 4 as the information that polishing process is completed should be transferred from 3 to 4.


##  Subsystem 4

|                     |Subsystem 4|           |            |
|---------------------|-----------|---------- |------------|
|                     |Subsystem 1|Subsystem 2|Subsystem 3 |
|Energy Interaction   |   no        |   no        |  yes          |
|Material Interaction |    no       |   no        |   yes         |
|Data Interaction     |    no       |   no        |   yes         |
|Spatial Interaction  |    no       |    no       |    no        |


**Explanation:**
There is a energy interaction between subsystem 3 and 4 because after the shoe is polished the notifier should notify the user that polishing process is completed so energy is transferred to switch on the notifier. there is a material interaction between between subsystem 3 and 4 because the shoe that is polished should be dispensed.there is a data interaction between subsystem 3 and 4 as the information that polishing process is completed should be transferred from 3 to 4.

