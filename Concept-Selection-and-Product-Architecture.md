### The identified and prioritised objectives,


**a. Machine must be affordable.**

**b. Reduce the material waste and damage due to hard polish.**

**c. Improve the quality of polishing the shoe.**

**d. Reduce the time of operation.**

**e. To improve shinning of the shoe.**

### Weightages for the objectives
|Objectives|Weightage|
|----------|---------|
|Machine must be affordable|9|
|Reduce the material waste and damage due to hard polish.|8|
|Improve the quality of polishing the shoe.|7|
| Reduce the time of operation|5|
|To improve shinning of the shoe|4|

### PUGH Chart

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Machine must be affordable|9|-|+|D|+|
|Reduce the material waste and damage due to hard polish.|8|--|++|D|+|
|Improve quality of polishing|7|-|+|D|-|
| Reduce the time of operation|5|-|-|D|-|
|To improve shinning of the shoe|4|-|+|D|-|
|**Positives**||0|5||2|
|**Negatives**||6|1||3|
|**TOTAL**||**-6**|**4**|**0**|**-1**|


**The Best concept Selected is DESIGN IDEA 2**


### Justifications:

|Design Idea No.| Objective | Score|Justification|
|---------------|-----------|------|-------------|
|1|Machine must be affordable|-|This one costs a bit higher as it has more number of components|
||Reduce the material waste and damage due to hard polish|--|More brushes and dedicated polish brushes consume more polish|
||Improve quality of polishing|-|The quality is not expected as the back portion of the shoe dosent get enough attention|
||Reduce the time of operation|-|The machine performs cleaning and polishing with 2 different sets of components so consuming more time|
||To improve shinning of the shoe|-|The sole is not cleaned properly|
|2|Machine must be affordable|+|This machine is costs decent|
||Reduce the material waste and damage due to hard polish.|++|There is very less material wastage as compared to datum|
||Improve quality of polishing|+|This design ensures coverage of all the portions |
||Reduce the time of operation|-|The rotating base consumes more time|
||To improve shinning of the shoe|+|The large sized brush cover all including the sole|
|3|Machine must be affordable||D|
||Reduce the material waste and damage due to hard polish.||D|
||Improve quality of polishing||D|
||Reduce the time of operation||D|
||To improve shinning of the shoe||D|
|4|Machine must be affordable|+|This machine is cheap ,thanks to its lesser number of components|
||Reduce the material waste and damage due to hard polish.|+|There is very less wastage of polish as well as less shoe material damage|
||Improve quality of polishing|-|The process is human based so we may not position the shoe properly|
||Reduce the time of operation|-|We must position each and every portion of the shoe and some are missed ussually|
||To improve shinning of the shoe|-|The backside of the shoe isnt polished and and sole is cleaned partially|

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


