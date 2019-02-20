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

![screenshot 11](https://user-images.githubusercontent.com/47131221/53000584-c04ee480-344e-11e9-9360-12f1a9b9862f.png)


 ## Glass box representation
![glass box 2](https://user-images.githubusercontent.com/47131221/52997826-a067f280-3447-11e9-9433-100ec8c5a741.png)
  
## Morphological Chart
|Function  |Mean1  |Mean2  |Mean3  |Mean4  |
|----------|-------|-------|-------|-------|
|Sense the shoe| Infrared sensors|Capacitive proximity sensors |Photoelectric sensors| Ultrasonic sensors|
|Spread polish over shoe|Spray|Dedicated brushes|Arm mechanism|Robot arm collection|
| Clean the dirt|Shoe wiper    |Vacuum pump   |Shoe bristle brush|Duster |
| Brush Movement |Rotating Horse hair brush|Fixed Brush to Robot arm|Brush attached to rack and penion|Brush with Wiper Mechanism|
|Notifications|Burglar alarm|Led light|LCD display|Buzzer|
|Polish shoe|Rollers|Brush at end of robot arm|Brush with rack and penion mechanism|Rotating circular brushes| 
|Despense Shoe|Robot Arm pick and place|Lift mechanism|Manual pick and place|Convier belt|
|Display the time|LCD display|LED display|LED bulb display|LED board display|
|Request the size|Tap switch|Numeric keypad|Touch pad|Voice command|
   
## Four conceptual models
Concept 1
![img_20190219_081446](https://user-images.githubusercontent.com/47131221/52986799-da70ce80-341e-11e9-9f59-7c8f355ca2a1.JPG)       
     
Concept 2
![img-20190219-wa0010](https://user-images.githubusercontent.com/47131221/52991862-81139a00-3434-11e9-8f55-ff9f252c122a.jpg)

Concept 3
![img_20190219_084021](https://user-images.githubusercontent.com/47131221/52987683-2bce8d00-3422-11e9-8aff-68a108ab73db.JPG)

Concept 4
![img_20190219_084444](https://user-images.githubusercontent.com/47131221/52987825-ccbd4800-3422-11e9-95f1-aa68938c2fc6.JPG)



