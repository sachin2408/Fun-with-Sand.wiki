# 1.1. Need Statement:
Sand art is becoming famous day by day. A robot manufacturing company is looking forward to showcase their product in an upcoming sand art exhibition by exhibiting a sand drawing robot. 

# 1.2. GATHERING PERTINENT INFORMATION 
Sand art is the practice of modelling sand into an artistic form. It involves varied techniques, materials and has embraced an array of subject matters. Lately, this art is gaining a lot of popularity. Robots are rapidly occupying various fields and field of art is one of them.

### Sand drawing machine:
Similar concepts of integrating art and engineering have been implemented before, where the robot is programmed to create a piece of art. Most robots working with sand have defined areas where the robot would interact with the sand (i.e. a sandbox), where the sand is manipulated by pushing or drawing in the sand. 
More relevant to designing our project are autonomous robots that do not have fixed areas where they work in, can align and position themselves fairly accurately, and are light and portable.

# EXISTING SOLUTIONS:
## 1. Beachbot:
![beach boat](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubb.PNG?raw=true)










                                     Fig 2. BeachBot-the first autonomous sand art robot [2]


### Technical Concept
The Beach-bot is 60 cm in length and 40 cm in both width and height. To provide maximal mobility and enough robustness a 3-wheel arrangement with differential drive back wheels and a steered wheel in the front is used.
Engineers used a thin but durable aluminium chassis sealed with rubber gaskets to prevent sand from infiltrating the internal machinery. The artistic action takes place at the back of the BeachBot, which is where the mechanized rake is mounted. It has seven points that can be raised and lowered independently by a series of servos. This allows the robot to vary the thickness of the lines it leaves in the sand. It’s an efficient little robot, but it’s the brains behind the shell that make it special.
To be able to draw precisely the BeachBot needs accurate localization. The concept consists of a laser scanner mounted on the robot plus reflective poles, marking the border of the drawing field. 
Smart software is used to transform images into sand art as well as to control the robot's movement to ensure a spectacular drawing process.
At just under two feet long and 15 inches wide and tall, the BeachBot can autonomously fill a 30-square-foot area of sand with images from the "Lion King" or "Finding Nemo" in under 10 minutes as shown in figure.3.

![beach boat](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubc.PNG?raw=true)







                                  Fig 3. BeachBot drawing an image on a beach [3]

### Testing, Prototyping, CAD Process
To come up with the final technical concept a lot of prototyping and testing needed to be done. The very first task was to set up a testing environment, which suited our needs. A mini test beach with 3 cubic meters of sand was set up.
To test different wheel arrangements and robot weights the “motorized prototype” was built.
To come up with an optimal mechanical solution for the drawing tool a lot of prototypes were build. (e.g. early rake prototype).

### Limitations
The BeachBot does have some limitations. Reflective poles must be placed on the beach by humans to define the canvas the robot draws on. Fine motor controls don't mix well with sand and salty surf, so in addition to building rubberized seals into the design to protect the sensitive internal workings.

### Conclusion
Not only is the final product beautiful, but the process of making it is a show of its own. It’s not every day you see turtle robots making sand art. This is the sort of thing that Disney might use for promotion or in future robotic technologies in its parks. However, the real value of the BeachBot research is in robotic path finding. In this case, it was applied to sand art, but the process of making a machine aware of where it is and how to get to a different location without being directly controlled every step of the way is important. It has potential applications in search and rescue, self-driving cars, and home automation.

## 2.Sand printing robot:

![sand printing robot](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubd.PNG?raw=true)









         Fig 4. Sand printing robot spelling out messages by making a series of dashes [4]

Next time you're stuck on a desert island, there's no need to scrawl your SOS in the sand with a stick -- get a robot to do it! Ivan Miranda’s sand drawing robot can print any sort of text on the beach. It's a strong improvement over a finger in the sand. The text looks a lot like a dot matrix format from the 60s and 70s, and that's for a good reason. Miranda is using a large linear actuator on large wheels, slowly moving one column at a time. It writes vertically, making indentations in the sand with a marker that drops up and picks up to fit each letter. The skinny columns give each letter maximum visibility.
This sand drawing robot is the genius work of Ivan Miranda, a self-confessed "hyperactive You Tuber and creator" based in northern Spain, who has racked up an impressive collection of projects, including 3D-printed robots, hovercraft and even a tank.
The robot is effectively a long bar that acts kind of like a printer, rolling across the beach and spelling out messages by making a series of dashes in the sand. A mechanical unit slides across the main metal bar and when it gets to the spot where it needs to draw, a little notch drops down and makes a stripe in the sand.




## 3. Sandscript - Automatic Sand Drawing Machine:

![sand script](https://github.com/sachin2408/Fun-with-Sand/blob/master/githube.PNG?raw=true)







                                       Fig 5. Mandala drawn on a Sandscript [5]
This device uses magnets to let you control a ball with three dials, tracing patterns in the sand. It can make symmetrical mandala patterns or randomized doodles on command. Set it and let it go or make tiny adjustments continuously. Sandscript comes with two steel balls; make your selection based on what level of detail suits your design aesthetic. And when you're ready to start over, just shake it like an Etch a Sketch, and your ephemeral designs will disappear into a blank canvas of sand.

### Product Specifications
Sandscript - Automatic Sand Drawing Machine
It is a ThinkGeek creation & exclusive
It designs mesmerizing sand drawings with magically magnetic zen garden
It Uses three knobs and makes symmetrical mandala patterns or randomized doodles on command
Balls can be chosen based on how fine of a detail suits one’s aesthetic (larger ball makes thicker lines)
Dimensions: 11 1/2" diameter
Weight: nearly 1 kg
Includes Sandscript automatic sand drawing machine, 2 stainless steel balls, 1 package of sand, and AC power adapter.

## 4. Sand-painting Autonomous Nomadic Depositor (S.A.N.D): 


![sandpainting](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubf.PNG?raw=true)








              Fig 6. an image of S.A.N.D[6]                                           Fig 7. CAD diagram [7]     



### Sand dispensing
 The main components in the sand dispensing system from top to bottom are the sand canisters, the canister plate, the six servo motors controlling sand flow, the collecting funnel, exit tube, and the nozzle.
 The sand is held in 6 containers on the robot, with each container holding different pre-colored sand (i.e. blue, red, yellow, black, green, and white). These receptacles are placed in a 2x3 formation, and are placed above the canister deck. 
The canister deck has 6 holes where the containers are fitted through. Tubes are attached to each sand canister, and sand flows through these tubes is controlled by servo motors that change the position of the tubes. 
Sand that falls through the tubes is collected in a common funnel. The exit tube attached to the base of the funnel delivers the sand to the nozzle. The current design of the nozzle is an overhanging hood that focuses the incoming sand into a square pixel. 
 
DIY project regarding the need statement:
 AUTOMATIC SAND ART MACHINE by JimRD (instructables.com):

 It is automated in such a way that whenever someone comes near it starts rotating, activating a PIR - Passive Infrared sensor.  

First photo shows the machine. The sand art frame is set inside a bowl which is attached to a bearing and pulley attached to a motor. In the green tea tin is the on/off switch and the PIR which turns the motor on whenever anyone comes near.
![diya](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubg.PNG?raw=true)





Second photo shows close up of geared down motor taken from a toy truck.
![2nd](https://github.com/sachin2408/Fun-with-Sand/blob/master/sand1.PNG?raw=true)




Third photo shows wiring to the Mosfet transistor, on/off switch, PIR, battery and motor.
![3rd](https://github.com/sachin2408/Fun-with-Sand/blob/master/sand2.PNG?raw=true)



                                                                                                                                                                                           
Fourth photo shows bowl mounted on a piece of jump rope handle with ball bearing inside, and pulley belt connecting motor pulley with bowl pulley.
![4th](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubi.PNG?raw=true)
                                                                 




Fifth photo shows wiring diagram. Over here, Mosfet is used because NPN transistor doesn’t provide enough current to motor.
![5th](https://github.com/sachin2408/Fun-with-Sand/blob/master/sand3.PNG?raw=true)














## Pablo Odysseus-Arduino powered sand drawing robot:

![pablo](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubh.PNG?raw=true)







                                  

                              Fig 8. Arduino powered sand drawing robot [8]


Pablo Odysseus is an autonomous bot that rakes art in the sand,
Hacker “Ulysse” has designed an autonomous beach art rover using an Arduino Mega and a pair of Micros.
While walking along the shore, the footprints you leave behind are mildly interesting, and perhaps you might go to the effort of scraping a pattern in the sand if you were feeling rather creative. If, however, you wanted to make drawings on a massive scale, Ulysse’ s robot “Pablo Odysseus” looks like an elegant solution.
The Arduino-powered rover uses two wheelchair motors to propel it along the beach, as well as a rake to leave a mark as to where it’s been. Navigation is provided by a GNSS receiver (a more general term for “GPS”), a digital compass, and an odometer set up on each of the motors. Meanwhile, USB dongles enable it to communicate wirelessly with a smartphone and laptop.
Now, Ulysse can simply program in an artistic pattern, and Pablo will take care of the rest! You can see more about this project on Hackaday.io and GitHub.

## Sisyphs-Sand art table:

![sisyphs](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubl.PNG?raw=true)







                                        Fig 9.  Sisyphs-Sand art table [9]

These sisyphs tables come in different sizes and are made of different materials as per the customer’s desire. Under the table is a two-motor robot (the "Sisbot") that moves a magnet which pulls a steel ball through the sand. The motors are controlled by a small Raspberry Pi computer which plays a set of path files, much like a music player plays an mp3 file. Sisyphus has no on/off switch; you simply plug it in and it automatically calibrates itself, loads a default playlist of paths, and begins playing. You can control playback – choosing favourite tracks or playlists – speed of play, and table-lighting from a mobile app or by using any browser to connect to Sisyphus with WiFi.
All Sisbots are two axis, polar plotters. The smaller versions (for sand fields < 40" diameter) are stepper-actuated, using Trinamic drivers. Brushless servomotors / drives are used for larger versions. High-level control is done by using code written in NodeJS, running on a Raspberry Pi 3. This includes both high-level motion control routines, file handling, and serving a two-way WiFi interface.
Software dimmable white LED lighting surrounds the sand field. Power is provided by a 12V DC universal switching supply for both the LED's and Sisbot. A single AC power cord plugs into a standard outlet (total power consumption <100W for smaller tables, <200W for 4-foot table). Designs can be easily translated from traditional Cartesian x-y coordinates using the Sisyphs path-file format.
 
## Components that may be required for the project:

### Features that our robot should have:
•	It should be easy to assemble and disassemble.
•	It should have a mode in which it is able to move on its own.
•	It should have a mode in which it can be fully controlled by us.
•	It should be easily customisable.

### With the above feature list in hand, components that might be required are:
•	Arduino board
•	Motor controller
•	Distance sensor
•	Bluetooth slave
•	Prototyping board and cables
•	USB cable

The Arduino board:
![arduino](https://github.com/sachin2408/Fun-with-Sand/blob/master/githubm.PNG?raw=true)





                                        Fig 10. The Arduino board [10]              
The Arduino board is the brain of the robot, as it runs the software that controls all the other parts.

The motor driver:
![motor](https://github.com/sachin2408/Fun-with-Sand/blob/master/motor.PNG?raw=true)





                                             Fig 11. The motor driver [11]
The Arduino board cannot directly control a motor. The tricky part is to be able to make the motor selectively run forward or backwards, which requires swapping power and ground inputs into the motor. There is a specialized circuit called an H-Bridge that can do this, and there are several implementations of this circuit readily available for the Arduino platform.

The Distance Sensor:

      ![sensor](https://github.com/sachin2408/Fun-with-Sand/blob/master/sensor.PNG?raw=true)



                                               Fig 12. The distance sensor [12]
Distance sensors send an ultrasonic signal forward and then wait to receive a bounced signal. Depending on how long the signal takes to bounce back the approximated distance to an obstacle can be calculated. This little device will be used to prevent the robot from hitting walls or other obstacles in its way.
The Bluetooth Slave:
![bluetooth](https://github.com/sachin2408/Fun-with-Sand/blob/master/bluetooth.PNG?raw=true)
                                               




                                          Fig 13. The Bluetooth slave [13]      
The easiest way to control the robot from a smartphone is via the Bluetooth serial interface that all modern smartphones have. The phone will act as a master, so a Bluetooth slave is needed for the robot.


The USB Cable:
![usb](https://github.com/sachin2408/Fun-with-Sand/blob/master/cable.PNG?raw=true)
                                                       




                                                  Fig 14. USB cable [14]
The Arduino board is connected to a computer via a USB port. The USB connection is used to upload software and also can be used as a power source when testing.

Other components required:
               Electrical components 	                Mechanical components
1.Microcontroller	1. Chassis(aluminium/plastic/wooden)
2.Rf module	2.Dc motors
3.Electrical Switch	3.Valves
4.Light-emitting diodes	4.Servo motors
5.Electric Battery	5.Linkage


Communication:
The robot can be directed the functions it can perform through our smartphones or computers using the Arduino software.

Budget: 
Looking at the market cost, quality, efficiency, built quality and user friendliness of the product, it would cost nearly Rs.5000.

 












