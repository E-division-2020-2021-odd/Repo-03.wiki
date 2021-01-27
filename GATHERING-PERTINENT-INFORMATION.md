# INTRODUCTION
![Ancient stamping machine](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/Ancient%20stamping%20machine%201.jpg?raw=true)

``fig.1 Ancient Stamping machine

![PASM](https://github.com/E-division-2020-2021-odd/Repo-03/blob/main/Ancient%20stamping%20machine%202.jpg?raw=true)

``fig.2 Semi automatic stamping machine

Stamping is process for reproducing text or images using a master form or templates. The process of stamping was manual.  Automatic stamping machine is one of the possible ways to reduce human effort .In day to day life, stamping is usually used in post offices, schools ,colleges etc. For a usual stamping to be ,it takes a lot of time and human efforts. Moreover, if the work that has to be done is more then it takes much time and patience to finish the job. So we are going to design an automatic stamping machine  in minimum cost and profitable output. Also the machine is simple, easy to maintain and operate. By using automating stamping machine it is easy to print the logo , name ,sticker on blank paper, metal and leather. There are many reasons for automating the process. The reason may be to reduce manufacturing lead time, to increase labour productivity or to to improve the work safety.

# Automatic stamping machine using old printer
## Introduction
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
                     Fig 1.Automatic Stamping machine old printer[11]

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
                     Fig 2.Circuit board[11]

https://youtu.be/SOlCg6FOdOg    [11]

https://youtu.be/tJ6oQep2cJI    [11]

https://youtu.be/caqT1HtjA14    [11]


 D.S Welkar[1], Automatic and pad printing machine is presented and analysed. In this stamping machine  working on principle of Microcontroller.

S.M. Pimpalgoankar[2], Automatic stamping machine for post card to overcome the usage of manual repetitive stamping work. It works on utilizing electric energy to mechancal energy by Rack and pinion mechanism for post card.

Akshay  Gundawar,[3] the idea behind the project is to create a pneumatic stamping machine at very low cost.

P.R Dadigamuwa,[4] automated paper gathering and folding machine consists of paper gathering , paper feeding ,paper folding and stamping mechanisms friction feed method used to make the paper feeding mechanism in proposed time.

Yusha. patel,[5] It is an arduino contolled paper stamping machine that works on an arduino controller which controls feed and stamping mechanism of paper.

Mr. Ravipothina,[6] this works on automatic pneumatic stamping machine with help of transformer , air compressor, solenoid switches and microcontroller.

Mohd jazrin bin shamsul bahrin,[7]  Programmable logic control  application for stamping operation. This machine is done by integrating Programmable logic control(PLC) with pneumatic driven stamping machine.

Ekta Tripathi,[8] a sorting and stamping machine have main task of sorting letters according to pin codes. This method highly efficient in sorting printed letters occupies very little space and is one time investment that provides invaluable future returns.

Mr. Chetan P.Sable,[9] In this design  and fabricating of paper plate making machining . it works on hydraulic cylinder.

Aditya kathar,[10] In this machining process pneumatic control system is used. In this machining process pneumatic control system.

## REFERENCES:

1.Mr.D.S.Welkar, Lalit S.Saindane,Niraj S.Nerkar, Harshal R. Baviskar , Vishal P.Sonawane  "AUTOMATIC STAMPING AND PAD PRINTING MACHINE", 7th International Conferance on Science, Technology and Management ISBN:978-93-86171-30-6,2005.
 
2.Mr S.M. Pimpalgoankar, Mr.S.V.Kale, Mr.S.G. Ghugal, Mrs.S.v.Borkar, "Automatic stamping machine for post card to over come the usage of manual repetitive stamping work", International journal for research in emerging Science and Technology , Special issue ,2007

3.Akshay Gundawar1, Yogesh Shahane2,Aditya Kathar3, Prof. S.A.shimple4, "Pneumatic stamping machine", Vol-3 Issue -3, IJARIIE-ISSN9(O)-2395-4396,2009,

4.Thivanka Kasun Gunawardena, P R Dadigamuwa and B G D A Madhusanka, Low Cost Automated Machine for Paper Gathering and FOLDING ", European Journal of Advances in Engineering and Technology, Vol2(2): 40-43,2009.

5.Yusha Patel,Prajakta Atale, Maitri Shah , R.S Deshmukh,"Arduino controlled  automatic  paper stamping machine." International Journal of scientific and Engineering research, volume 8, issue 2, ISSN 2229-5518 2009

6.Mr. Ravipothina,B.Raju, G. Upendra Kumar , " Automatic pneumatic stamping machine" , International Journal of and Magazine of Engineering , Technology  Manegement and Research , 2008

7.Mohd Jazrin Bin Shamsul, Programmable logic control application for stamping operation", University Teknikal Maleshiya Melaka, 2008.

8.Ekta Tripati, Pwan Chaudhary, "Material sorting and stamping machine", international journal of current trends in engineering and research, e-ISSN 2455-1392 Volume 3 Issue 5, 163 -  169 Scientific Journal Impact Factor;3.468, may 2011

9.Mr. Chetan P.Sable, Prof.P.D Kamble,Mr.Dhiraj D.Dube, "Design and Fabrication of paper plate making machining"IJRAME,VOL-1,issue-8;2321-3051,2017

10.Aditya Kathar, Prof S.A Shimple ,"Design and Fabrication of Pneumaic stamping machine , vol-3,issue-3, IJARIIE-ISSN-2395-4396,2017.






**REFERENCES**
[11].  https://www.instructables.com/Transformation-of-old-printer-to-automated-stampin/


[1A] https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.scrapbook.com%2Farticles%2Fthe-history-of-stamping&psig=AOvVaw1vj_0XHFX40aeTE7IZUOGB&ust=1611572829464000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCIC8jea2tO4CFQAAAAAdAAAAABAD
[1B]https://www.florineleatherandstyle.com/2017/05/02/kingsley-machine/
