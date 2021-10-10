Welcome to the 9th-Grade-Project wiki!
==Solid Works Tutorial==

[[Jude & Harry's Solidworks Tutorial]]

== Project Proposal ==


[[File:IMG_0213.jpg|250px|Thumb|right]]

'''Criteria'''
* Have the trash can open when you put your hand in front of it.
* Have the lid open large enough so the person can input their trash.
* Have the trash can open within 1-5 seconds of you putting your hand in front.

'''Nonnegotiable'''
* Get a trashcan with our own money.
* Finish before Jude Leaves for South Africa.
* Get the HC-SR04 connected to the trashcan.

'''Measurement of Success'''
 Our measurement of success is to make our trashcan work
 3 times in a row without lag because we have been having
 trouble with lag and if we do this we would be done 

'''Materials Used'''
* HC-SR04
* Arduino
* Desktop Trashcan
* Hot Glue Gun
* Scissors
* Wires
* Battery
* Drill
* Switch 
* Thick string

== Scope ==

We believe that this project will have a medium difficulty but it will be very time consuming.
It will be vary time consuming due to the different variables that are out of our control like
shipping time for the trash can, prototyping, and 3D printing.

==Projected schedule==

{| class="wikitable"
|-
! '''Date'''
! 10/12 
! 10/19
! 10/26
! 11/2
! 11/9
! 11/16
! 11/23
! 12/7    
! 12/14     
! 12/21     
! 1/9     
! 1/19    
! 2/6    
! 2/15   
! 2/28 
! 3/6  
|-
| '''Goal for the week'''
| Decide Which Project We Are Doing
| Start SolidWorks Tutorial
| Complete SolidwWorks Tutorial 
| Formulate Wiki and Beginning of Proposal
| Finish Creating Wiki and Proposal
| Buy Trashcan Read about HC-SR04
| Start Coding & Wiring
| Continue Code and Wiring
| Try to get Coding done before Midterm Break
| Work on Trashcan find dimensions for Trashcan
| Have a Working Wiring
| Start Working on Box for Arduino
| Try to find how to open hatch and keep working on Box
| Finish Box and put Servo in Trashcan
| Servo Holder and Assembly Of Box
| Try to Assemble Everything and get working
|-
| '''What we completed in the given week'''
| We came up with Ultrasonic Trashcan Idea    
| We are doing a revolves Solidwork Tutorial
| Had Trouble at beginning of week with Tutorial because we needed to figure out what equations were but we got help
| Made this Wiki and we started drawing the proposal
| Finished doing proposal and trying to find a small trashcan to buy
| Harry got a HC-SR04 and read about it and I found a trashcan to buy and bought it, hoping it arrives soon
| We started trying to find out how to use the code we got from Hc-SR04 to implement into trashcan
| We got most of the coding done but not full clean turns
| Wiring is almost finished and implementing a switch in coding
| We are trying to finish up wiring while Jude is working on a box for the arduino and everything
| Harry went down to the lab and cut holes in the trashcan so it can open with the servo
| Jude is almost done with box and we realized we need to add a measurement of success so we need to do that
| We realized that we need a servo holder so Jude has been working on that and Harry has been working in the lab cutting out our box
| Servo Holder is done Harry is putting the box together
| Servo Holder Printed and we are putting a hole in the bottom of the trashcan for wiring and to keep servo holder in place
| Harry cut out holes and did wires we are basically done with project, making wiki and everything
|}

== Automatic Garbage Can ==
 ''We are making a automatic garbage can that uses a servo and is activated by a sensor.
 We will also incorporate a switch, 9V battery and an LED power light.
 We will have the servo at the bottom of the trashcan and it will be connected to a wire which will connect to the lid.
 This will allow us to use the servo to pull the lid down and up.''

=== Project Progress, Steps,  Documentation===

1. This is a picture of our Trash Can right after we received it.
 - We had a few debates on whether we wanted a larger or smaller trash can and we came up with a few reasons.
 - We said that with a larger Trash Can we would have more space and we wouldn't necessarily need a box.
 - Also, With a smaller Trash Can, we get to make a box to fit next to it or around it, as we did. 
 - The main reason we chose a smaller Trash Can is because we wanted to pull the lever easier than a larger one and we didn't want to seem like we were copying Harrison and Nico.

2. This is Harry's first attempt at the code for our project. 
 - In the picture, it is very small so if you enlarge it, it will be easier to see.
 - I searched through our student files to find this picture and it shows how we first thought our Trash Can would work, but then we shifted entirely to a new path with the code.

3. Here is an early view of what our wiring looked like
 - This is when we were determining our problems with the code and going back to make tweaks before we shifted to the box.
 - We spent lots of time going back and adding new things during this phase and it took us around a month.

4. This is a Solidworks view of what our servo holder looks like
 - This servo holder is the one we use inside of our box and I had to continually tweak it.
 - My major addition is the holes on the side so we could screw it down so the servo wouldn't move when it was activated.

5. Here is the first Idea I had for our Servo Holder
 - Now that I look back at this I don't know why I thought this was a good idea.
 - If you look at the box you can see the servo is actually not facing up but it is layed on its side.
 - with this design, I would have had to put it on a wall and it would cause much more work.

6. This is what our box looks like in SolidWorks without the top and bottom pieces
 - I spent a lot of time on this box and its shape
 - The main reason it is curved is that the entire box fits directly underneath the trash can so I had to implement a curved shape to make it look nice
 - Now that I look back at this, I realize I spent a lot of time on this one part of the box and I could've easily made a square one that fits underneath

7. This is what the top of our box looks like fully printed out
 - I chose this view instead of the SolidWorks view because I added the names on top in adobe illustrator.
 - This is where the box fits underneath the trashcan because it fits in the hole on the top.
 - My first idea was to never cut a whole but make a small circle extruded cut that doesn't fit through the whole laser cut, then I decided that would be too much time.

8. Here is what our finished box looks like
 - This is a picture from above of what our finished box looks like.
 - This design has a few errors because the wires get pushed down if the trash can fits on top.

=== Pictures that Relate to Images above ===

1.[[File:Trashcan.jpg|200px]]                    2.[[File:Spiipp.PNG|200px]]                    3.[[File:WiringJude.jpg|100px]]  

4.[[File:Servobox2.PNG|200px]]                   5.[[File:Servobox.png|100px]]                  6.[[File:Ultrasonicbox.PNG|200px]]

7.[[File:IMG 1720.jpg|200px]]                   8.[[File:IMG_1718_(1).jpg|200px]]

=== Code ===


<div style="height:41em; overflow:auto; border: 1px solid #008">
  <syntaxhighlight lang="c">
#include <Servo.h>
int trigPin = 3;    //Trig pin is the pin for the trigger on the sensor, and it sends the signal out
int echoPin = 4;    //Echo is the pin that recives the signal
long duration, cm, inches;
Servo myServo;
int val;
int pos;
int num = 0;
void setup() {
  //Serial Port begin
  Serial.begin (9600);
  //Define inputs and outputs
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  myServo.attach(5);
}
 
void loop()
{
   getDistance();
  Serial.print(inches);
  Serial.print("in, "); //tells it to print in inches and centimeters
  Serial.print(cm);
  Serial.print("cm");
  Serial.println();
   
   if(cm <= 20){
 num++;
 
 }
  // Read the signal
  if((num%2)==0){
    myServo.write(180);
  }
 if((num%2)==1){
   myServo.write(0);                    // waits 15ms for the servo to reach the position
  }
 
 
  delay(1000);
}
 
void getDistance() {
  // The sensor is triggered by a HIGH pulse
  // Give a short low pulse beforehand to make sure you get a clean high pulse:
  digitalWrite(trigPin, LOW);
  delayMicroseconds(5);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  pinMode(echoPin, INPUT);
  duration = pulseIn(echoPin, HIGH);
  // converts the time it takes the signal to return into a distance (centimeters or inches)
  cm = (duration/2) / 29.1;
  inches = (duration/2) / 74; 
}


  </syntaxhighlight>
</div>

== Notes & suggestions ==
* This project took a little longer than expected due to unforeseen issues like the Shipping time for the box and other small things that caused this project to take a little longer.
* We quickly feel off of our first schedule which also moved back our finish date a lot.
* Make sure you pay close attention while doing the Arduino assignments before this project because they help a lot.
* We drilled holes and made cuts before we knew we would need them which wasn't the brightest idea.

===Fritzing & Video===
[[File:Fritzing ss.PNG|200px]]

-This Fritzing correctly shows our wiring.



{{#ev:youtube|-LbNEk2j-zU}}

-Here is our project working!
