## Problem definition
### "Design a shoe polishing machine which is affordable and which has reduced material waste and damage along with reduced time of operation and human effort with improved quality of polishing and shinning. The size of the machine should not exceed the dimension 28 * 8 * 10 inches, weight of the machine should not exceed 4kg and time required to complete the project should be less than 50 days and the project should not cost more than Rs. 5000.The machine should notify the user after completion of the polishing process and The machine should give a notification when polish box is about to go empty. The machine should start automatically when the shoe is placed on it and it should also display the time remaining for the completion of the polishing process and also the machine should have a power backup to work in times of power shut down."
## Inputs and Outputs of a system
|  Inputs   |    Outputs  |
|-----------|-------------|
|1. Electrical energy |  Mechanical energy  |
|2. Shoe polish       | Polished shoe       |
|3. Size of shoe      |Notifications        |
## Black box
![screenshot 9](https://user-images.githubusercontent.com/47131221/52959138-897bbe80-33bb-11e9-87ea-d2014ec3599f.png)
## Functions of the system
1. Shoe identification.
2. Shoe cleaning.
3. Polishing shoe.
4. Completion notification.

## User action and system behavior.

|      |Shoe identification|                 |
|------|-------------------|-----------------|
|steps |User action    |System behavior  |
|1.    | Place the shoe|                 |
|2.    |               |Notify the user whether the polish box is empty or filled|
|3.    |fill the polish box|                           |
|4.    |                   |Sense the shoe|
|5.    |                   |request size of the shoe|
|6.    | Input size of the shoe|               |
|7.    |                       |read size of the shoe|

|      |Shoe cleaning    |                |
|------|-----------------|----------------|
|Steps |User action      |System behavior  |
|1.    |                 | Clean the dirt |
|2.    |                 | Dispense the dirt|

|      |Polishing the shoe|                |
|------|------------------|----------------|
|steps |User action       |System behavior |
|1.    |                  |Load the shoe polish|
|2.    |                  |Extract the shoe polish|
|3.    |                  |Spread the shoe polish over the shoe|
|4.    |                  |Polish the shoe  |

|      |Display the shoe  |                |
|------|------------------|----------------|
|Steps |User action       |System behavior |
|1.    |                  |Notify the user that polishing process is completed|
|2.    |                  |Dispense the shoe |
|3.    |Collect the shoe  |                  |
## Functional tree
![screenshot 8](https://user-images.githubusercontent.com/47131221/52957985-107b6780-33b9-11e9-9cf1-d0cb5e85043c.png)

 ## Glass box representation
![img-20190218-wa0006](https://user-images.githubusercontent.com/47131221/52958588-643a8080-33ba-11e9-81d0-0b5874fbb4fa.jpg)  
## Morphological Chart
|Function  |Mean1  |Mean2  |Mean3  |Mean4  |
|----------|-------|-------|-------|-------|
|1.Sense the shoe| Infrared sensors|Capacitive proximity sensors |Photoelectric sensors| Ultrasonic sensors|
|2. Clean the dirt|Shoe wiper    |Vacuum pump   |Shoe bristle brush|Duster |
|3. Polishing shoes |Rotating Horse hair brush|Fixed Brush to Bobot arm|Brush attached to rack and penion|Brush with Wiper Mechanism|
|4.Notifications|Burglar alarm|Led light|LCD display|Buzzer| 
   ## Four conceptual models
Concept 1
![img_20190219_081446](https://user-images.githubusercontent.com/47131221/52986799-da70ce80-341e-11e9-9f59-7c8f355ca2a1.JPG)       

Concept 2
![img_20190219_082405](https://user-images.githubusercontent.com/47131221/52987160-122c4600-3420-11e9-84ee-3db57ed02476.JPG)
     
Concept 3
![img_20190219_084021](https://user-images.githubusercontent.com/47131221/52987683-2bce8d00-3422-11e9-8aff-68a108ab73db.JPG)

Concept 4
![img_20190219_084444](https://user-images.githubusercontent.com/47131221/52987825-ccbd4800-3422-11e9-95f1-aa68938c2fc6.JPG)

Concept 5
![img-20190219-wa0010](https://user-images.githubusercontent.com/47131221/52991862-81139a00-3434-11e9-8f55-ff9f252c122a.jpg)
