# Sprint 1

## Subsystem name: cleaning and polishing
## Building Phase
Here in this phase, there are two racks and six pinions. one rack and three pinions are used for sliding the brush from one end to another end of the shoe for cleaning and polishing the sides of the shoe, and one more rack and the other three pinions are used to move the brush  forward and backwards here for this rack a dc geared motor of 500rpm is attached  through the L clamp and a brush is fixed to this motor for cleaning and polishing the shoe. for applying the polish to the shoe there is a servo and to this servo, a rod is attached and to this rod the polish box is attached.  
## Fabrication Plan
The racks and pinions and the motors used to slide and move the rack forward and backwards fixed to the acrylic sheet. the acrylic sheet is cut by laser cutting and finally, the acrylic sheet is sprayed with black paint
 
## Interaction aspects details after building

 There is a data interaction between cleaning polishing and sensing the shoe since after the shoe is sensed by the ultrasonic sensor the cleaning and polishing process should start automatically and hence there is a data interaction.there is a material interaction because the shoe that is sensed in the sensing the shoe phase  should be handed over to  cleaning polishing so that the cleaning and polishing process can start.there is a data interaction between cleaning polishing and notifier because after the cleaning and polishing process is completed  the notifier  should notify the user  that the process is completed and when the polishing process is going on there is a data interaction between cleaning polishing and the notifier as the notifier should notify that the polishing process is going on.
 
 ## Program 
 #include<Servo.h>

 Servo s1,s2;

 int i,j;

 void setup() 
{

pinMode(12,OUTPUT);
              
pinMode(11,OUTPUT);

pinMode(10,OUTPUT);

pinMode(9,OUTPUT);

pinMode(8,OUTPUT);

pinMode(7,OUTPUT);

pinMode(6,OUTPUT);

pinMode(5,OUTPUT);

pinMode(4,OUTPUT);

pinMode(52,OUTPUT);

pinMode(50,OUTPUT);

s1.attach(3);

s2.attach(2);


digitalWrite(12,HIGH);

digitalWrite(11,HIGH);

digitalWrite(10,HIGH);

digitalWrite(9,HIGH);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(6,LOW);

s1.write(180);

s2.write(180);



}

void loop()
{
  
delay(3000);

s1.write(65);
  
digitalWrite(4,HIGH);//buzz

delay(100);

digitalWrite(4,LOW);

delay(100);

digitalWrite(4,HIGH);//buzz

delay(100);

digitalWrite(4,LOW);

delay(100);





digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(3300);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);




digitalWrite(7,LOW);

digitalWrite(8,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(6,HIGH);

digitalWrite(9,LOW);

digitalWrite(10,HIGH);

delay(17900);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);

digitalWrite(6,LOW);

digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);


digitalWrite(12,LOW);

digitalWrite(11,HIGH);

delay(4950);

digitalWrite(12,HIGH);

digitalWrite(11,HIGH);


digitalWrite(10,LOW);

digitalWrite(9,HIGH);

delay(9100);

digitalWrite(10,HIGH);

digitalWrite(9,HIGH);


digitalWrite(7,LOW);

digitalWrite(8,HIGH);

delay(400);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);





digitalWrite(6,HIGH);

delay(4000);

digitalWrite(6,LOW);


digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(1000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);


digitalWrite(10,LOW);

digitalWrite(9,HIGH);

delay(8600);

digitalWrite(10,HIGH);

digitalWrite(9,HIGH);



digitalWrite(12,LOW);

digitalWrite(11,HIGH);

delay(4780);

digitalWrite(12,HIGH);


digitalWrite(11,HIGH);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(6,HIGH);

digitalWrite(9,LOW);

digitalWrite(10,HIGH);

delay(17700);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);

digitalWrite(6,LOW);

digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);



digitalWrite(11,LOW);

digitalWrite(12,HIGH);

delay(9420);

digitalWrite(12,HIGH);

digitalWrite(11,HIGH);//end of cleaning                                                 


s2.write(100); //apply polish

delay(1200);

digitalWrite(6,HIGH);

delay(500);

digitalWrite(6,LOW);

s2.write(180);

digitalWrite(10,LOW);// back to initial position

digitalWrite(9,HIGH);

delay(17500);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);


digitalWrite(7,LOW); //from first

digitalWrite(8,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);


digitalWrite(6,HIGH);

digitalWrite(9,LOW);

digitalWrite(10,HIGH);

delay(17700);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);

digitalWrite(6,LOW);

digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(2900);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(12,LOW);

digitalWrite(11,HIGH);

delay(5050);

digitalWrite(12,HIGH);

digitalWrite(11,HIGH);
                                  // POLISHONCE AGAIN

s2.write(100); //apply polish

delay(1500);

digitalWrite(6,HIGH);

delay(100);

digitalWrite(6,LOW);

s2.write(180);
                                  


digitalWrite(10,LOW);

digitalWrite(9,HIGH);

delay(8900);

digitalWrite(10,HIGH);

digitalWrite(9,HIGH);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

delay(400);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);




digitalWrite(6,HIGH);

delay(4000);

digitalWrite(6,LOW);

digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(5000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(10,LOW);

digitalWrite(9,HIGH);
delay(8700);

digitalWrite(10,HIGH);

digitalWrite(9,HIGH);


digitalWrite(12,LOW);

digitalWrite(11,HIGH);

delay(4760);

digitalWrite(12,HIGH);

digitalWrite(11,HIGH);


digitalWrite(7,LOW);

digitalWrite(8,HIGH);

delay(2900);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(6,HIGH);

digitalWrite(9,LOW);

digitalWrite(10,HIGH);

delay(17600);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);

digitalWrite(6,LOW);

digitalWrite(8,LOW);

digitalWrite(7,HIGH);

delay(3000);

digitalWrite(8,HIGH);

digitalWrite(7,HIGH);

digitalWrite(10,LOW);

digitalWrite(9,HIGH);

delay(17600);

digitalWrite(9,HIGH);


digitalWrite(10,HIGH);


digitalWrite(11,LOW);

digitalWrite(12,HIGH);

delay(9900);

digitalWrite(12,HIGH);


digitalWrite(11,HIGH);






for(j=0;j<10;j++)//     top cleanng
{
for(i=50;i<130;i++)
{
  s1.write(i);
  delay(20);
}
for(i=130;i>50;i--)
{
  s1.write(i);
  delay(20);
}
j++;
}
s1.write(180);
}
Built subsystam photo
 ![cleaning](https://user-images.githubusercontent.com/47131221/57346928-2144a980-716e-11e9-905d-337865e48a2f.PNG)
## Functionality test
the rack and pinion is cleaning and polishing the sides of the shoe completely and is able to take the polish.                