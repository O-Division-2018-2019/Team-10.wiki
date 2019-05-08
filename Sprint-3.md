# Sprint 3
## Subsystem name: Notifier
## Building Phase
In this phase the notifier will notify the user. when the shoe is detected by the ultrasonic sensor it will notify the user that the shoe is getting ready by the yellow LED.when the cleaning and polishing process is going on it will notify the user that polish in progress by the red LEDand when the polishing process is completed it will notify the user that completed by green LED.
## Fabrication Plan
The circuit connections,Arduino and the other components are covered by the box that  is  made of foam sheet and this box act as notifier as it holds all the three LED's 
## Interaction aspects details after building
there is a data interaction between cleaning polishing and notifier because after the cleaning and polishing process is completed the notifier should notify the user that the process is completed and when the polishing process is going on there is a data interaction between cleaning polishing and the notifier as the notifier should notify that the polishing process is going on.there is a data interaction between detection of the shoe and the notifier because as soon as the shoe is detected the notifier should notify that the shoe is getting ready for the cleaning and polishing process
## Program
digitalWrite(5,HIGH);//getting ready led on

digitalWrite(5,LOW);//getting ready led off

digitalWrite(52,HIGH);//process led on

digitalWrite(52,LOW);// process  led off

digitalWrite(50,HIGH);//completed led on

digitalWrite(4,HIGH);//buzz

delay(500);

digitalWrite(4,LOW);

delay(500);

digitalWrite(4,HIGH);//buzz

delay(500);

digitalWrite(4,LOW);

delay(500);

digitalWrite(4,HIGH);//buzz

delay(500);

digitalWrite(4,LOW);

delay(3000);

digitalWrite(50,LOW);//completed led off

Built subsystem photo
![notifier](https://user-images.githubusercontent.com/47131221/57347049-931cf300-716e-11e9-93b8-58f988e66f70.PNG)