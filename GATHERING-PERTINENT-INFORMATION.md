## 1.1 QUESTION AND ANSWER
|sl.no| Questions asked  |  Answers   | Objective |Functions  | Constraints|
|-----|------------------|------------|-----------|-----------|------------|
|1|What is the budget of the machine?| 4500 |||✔|
|2|What should be the size of the machine?|1.5x1.5x1.5|||✔|
|3|Should the machine be portable?|yes|✔|
|4|What are some of the products on which the machine will stamp?|sweet||✔|
|5|What should be the shape of the sweet? | circle shape |||✔|
|6|What is the number of sweets to be stamped per stamp?|1|||✔|
|7|Should the machine be able to detect the sweet to be stamped?|yes||✔|
|8|Do you want the machine to roll the next sweet automatically?|yes||✔||
|9|What should be the weight of the machine?| light weighing |✔|||
|10|How should the machine be?|It should be hygienic, attractive and safe to use|✔||
|11|What should be the ideal time for the machine to run?| 3 hour|||✔|
|12| Should the machine hold the sweet?|Yes||✔|
|13|Does the machine store the sweet?|Yes||✔|
|14|Does machine should revert back to its original position? |Yes||✔|
|15|Does machine should indicate after completion |Yes||✔|

## 1.2 Identifying Clients Objectives
|Sl.no |Objectives|
|------|----------|
|1| Machine should be portable|
|2| Machine should be hygienic|
|3| Machine should be light weight|
|4| Machine should be safe to use|
|5| Machine should be attractive|

## Problem definition version 1.1:-
_Design a automatic stamping machine , which should be portable , light weighing, and hygienic stamping process and should be user friendly_.

## 1.3 Identify constraints
|Sl. no| Constraints|
|------|------------|
|1| Cost of the machine should be within Rs-4500|
|2|The machine should work for 3 hours continuously|
|3|Dimensions 1.5x1.5x1.5|
|4|Shape of the sweet should be circle|
|5|Machine should stamp one sweet per stamp|

## Problem definition version 1.2:-
_Design a automatic stamping machine , which is able to do accurate and hygienic process, it should be able to stamp one sweet per stamp. The shape of the sweet should be circle. Machine should work 3 hours continuously. Budget to build machine should not exceed 4500 rupees. Machine should not exceed the volume of 1.5 cubic feets_.

## 1.4 Establish Functions
|Sl. no |Functions|
|-------|---------|
|1|Detect the sweet|
|2|Hold the sweet|
|3|Roll the next sweet automatically|
|4|It should  revert back to it's original position|
|5|Store the sweet|
|6| Stamp on the sweet|
|7| Indication of completion|

## Problem definition version 1.3:-
**Design a automatic stamping machine , which  should be portable ,stable and light weighing. It should do hygienic stamping process. It  should be user friendly. It should be able to stamp one sweet per stamp. The shape of the sweet should be circle. Machine should work 3 hours continuously. Budget to build machine should not exceed 4500 rupees. Machine should not exceed the volume of 1.5 cubic feets. Machine should detect the sweet, roll the next sweet automatically. After stamping it should revert back to it's original position. It should store the sweet safely and indicate the user after the stamping is completed. Materials used to build it should be non toxic**. 

# INTRODUCTION
![Ancient stamping machine](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/Ancient%20stamping%20machine%201.jpg?raw=true)

fig.1 Ancient Stamping machine

![PASM](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/Ancient%20stamping%20machine%202.jpg?raw=true)

fig.2 Semi automatic stamping machine

Stamping is process for reproducing text or images using a master form or templates. The process of stamping was manual.  Automatic stamping machine is one of the possible ways to reduce human effort .In day to day life, stamping is usually used in post offices, schools ,colleges etc. For a usual stamping to be ,it takes a lot of time and human efforts. Moreover, if the work that has to be done is more then it takes much time and patience to finish the job. So we are going to design an automatic stamping machine  in minimum cost and profitable output. Also the machine is simple, easy to maintain and operate. By using automating stamping machine it is easy to print the logo , name ,sticker on blank paper, metal and leather. There are many reasons for automating the process. The reason may be to reduce manufacturing lead time, to increase labour productivity or to to improve the work safety.






#  EXISTING SOLUTION
## Automatic stamping machine using old printer
### Introduction
 Automatic stamping machine is one of the useful machine in many kind of organization like university, government office, post office, banks etc. currently in many organization man or women appointed for stamping job, so our stamping machine does the same work as man or women appointed for such
stamping machine. this prototyped machine automatically does the operation like detection of paper, rolling of next paper, auto filling of ink
etc. To overcome this all drawbacks on conventional stamping process this mechanical system which can work over infinite time with
good accuracy, clarity and save the wastage of time is been proposed. This system will work more efficiently as the human nature which feels the
laziness will not be seen in the proposed system. The proposed system also will take care of selection of single paper of each time, stamping it
with position accuracy, and collection of the papers as required.

### Modes of working
 This system works in two modes 
* Stamp position adjustment mode:While this mode we can adjust the position of stamp carriage on the paper wherever we want
* Stamping mode:During this mode machine work in automatic process it accepts paper give impression of stamp and collect paper with paper out mechanism.
   
_Mode switching selection is carried out by one SPDT slide switch connected to A1 pin of the arduino_
![ASM using printer](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/existing%20solutions.PNG?raw=true)
                     Fig 3.Automatic Stamping machine old printer[11]

## Main components to be used:
|Sl no.|Name of the component|
|-|-|
|1| Arduino UNO x 1 pcs as a controller or to upload code in Atmega 328 chip|
|2| Atmega 328 p-pu x 1pcs| 
|3| LCD display 16x2  x 1pcs to count| 
|4| Micro servo x 1pcs to elevate the paper rest platform for paper out process| 
|5| Push Pull Type Solenoid Electromagnet switch x 1pcs|
|6| DC motor x 2pcs depend on your paper out mechanism|
|7| L293D Motor driver IC s x 3pcs to control all motors and actuators|
|8| Bug strips x 2pcs for connections|
|9|IR led (Transmitter and receiver) x 1pair|
|10| 7805 IC x1pcs regulator IC 5V|
|11| slide switch x 1pcs to control two modes selection of operation|
|12| push buttons x 3pcs reset microcontroller and carriage motions|
|13| 16Mhz crystal oscillator x1pcs clock for Atmega 328|
|14| 10K Ohms resistance x 3pcs|
|15| 22pF capacitors x 2pcs|
### Mechanical components:
|Sl no.|Name of mechanical components|
|-|-|
|1| 8mm diameter rod 1 meter in length cut according to your printers length to support carriage|
|2| Washer (Thick one with min 9mm inner diameter )|
|3|Aluminum Strip of (1mm thick 25mm width and 180mm length)|
|4| Screw and nuts|
|5| Mechanical Tools|

**Circuit board**


![Circuit Board for existing solution](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/Circuit%20board%20for%20existing%20solution.PNG?raw=true)
                     Fig 4.Circuit board[11]

https://youtu.be/SOlCg6FOdOg    [11]

https://youtu.be/tJ6oQep2cJI    [11]

https://youtu.be/caqT1HtjA14    [11]

## LITERATURE SURVEY
###  2.1 Automatic Punching Machine: A low cost approach;( 2014) Arun S,Sree Rajendra and Vijayavithal Bongale
The proposed work describes the design and fabrication of prototype of automatic punching machine controlled by PLC and shedding light on the working principle and the hardware structure of the system. Punching or pressing process is one of the most important and necessary processing step in sheet metal industry. By automating this process one can have a greater control over the process Programmable Logic Controllers are used for the control of the system. This system can replace existing manual feed and operated punching and pressing machines. By interfacing PLC controls with the conventional machines, it is possible to achieve good results in the form of reduced manufacturing lead time, reduced cost and increased safety of the worker.


   ![PLC](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/PLC.jpg?raw=true)
     fig 5.PLC Controller[12]

### 2.2 Kinematic Design & Development of Automatic Paper Stamping Machine by using CAM & FOLLOWER Mechanism(2015-16);Raj Kumar Sharma, Rakesh Patwal, Rakesh Kumar Yadav, Vijay Pratap
This project is basically an automation based control system. The project is done by integrating cam and follower driven stamping machine. This machine will run on several steps of process that is paper feeding, and stamping. The purpose of this project is to generate the correct sequence of events for a
stamping machine by designing the cam and follower and by controlling the motions of cam, conveyor and printer which is used for paper feeding with the help of some circuit mechanisms such as relays, electronic timers etc. The cost of stamping paper by the machine is very less as compare to the man.
Time taken by the machine to stamp is more as compare to man. Our machine can stamp only A4 sheet (It depend upon printer) but man can stamp any size of paper. Machine can work for long hours without break but man needs break. Speed of machine to stamp is constant but the speed of man is decrease with time. Our machine required electricity to operate while man doesn’t. Our machine can stamp only at specified position but man is flexible, so it can Stamp any position.


![C & F](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/CAM%20&%20Follower.PNG?raw=true)
     fig 6.CAM & FOLLOWER Mechanism[13]

###  References:
