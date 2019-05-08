# Sprint 2
## Subsystem name: Sense the shoe
## Building Phase
In this phase, there is an ultrasonic sensor used for the detection of the shoe. the user has to place the shoe on the shoe base and the ultrasonic sensor detects the shoe and then the cleaning and the polishing  process starts as soon as the shoe is sensed by the ultrasonic sensor
## Fabrication Plan
Here the shoe base is made of acrylic sheet. the acrylic sheet is cut by laser cutting and on the shoe base there is a clamp for supporting the shoe and finally, the acrylic sheet is sprayed with the black paint.
## Interaction aspects details after building
There is a data interaction between cleaning polishing and sense the shoe because only after the shoe is sensed the cleaning and polishing process should start and .there is a material interaction because the shoe that is sensed in the sensing the shoe phase should be handed over to cleaning polishing so that the cleaning and polishing process can start.there is a data interaction between detection of the shoe and the notifier because as soon as the shoe is detected the notifier should notify that the shoe is getting ready for the cleaning and polishing process
## Program
const int trigPin = 48;

const int echoPin = 49;

long duration;

int distance;

void setup()
{
  
pinMode(trigPin, OUTPUT); 

pinMode(echoPin, INPUT);
 
Serial.begin(9600); 

}

void loop()
{

digitalWrite(trigPin, LOW);

delayMicroseconds(2);


digitalWrite(trigPin, HIGH);

delayMicroseconds(10);

digitalWrite(trigPin, LOW);


duration = pulseIn(echoPin, HIGH);


distance= duration*0.034/2;


if(distance==5)

{
  //if true then the machine starts 
}

}
Built subsystem Photo
![sense shoe](https://user-images.githubusercontent.com/47131221/57322345-f4b67080-7120-11e9-8986-e4fdd3b3710b.PNG)
## Functionality test plan
the ultrasonic sensor is able to detect the shoe and as soon as the shoe is detected the cleaning and polishing process starts
