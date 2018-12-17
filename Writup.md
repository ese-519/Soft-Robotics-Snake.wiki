# Soft Robotics Arm
### ESE 519
### Ritika Gupta and Dan Lin

#
# Introduction

The purpose of this project is to design, fabricate and test a six-segment snake shaped soft actuator array that can be manipulated to reach certain location in coordinates. Each actuator can be controlled individually using the commands from the microcontroller or using a potentiometer for each. This has potential applications in medical domain. For example, in laparoscopic surgery this soft actuator array can replace the rigid material laparoscope to minimize the damage to the patient’s body.  

# System architecture

The process of developing such a system can be divided into three parts: fabrication and mechanical prototyping, electronics, and software. 
The overall system consists of the following components:
A pump
6 soft actuators
3 common solenoids and 1 solenoid for each actuator
1 potentiometer for each actuator
1 pressure transducer

![Figure.1: overall system](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.1.jpg)
Figure.1: overall system

The fabrication part involves designing and experimenting with a range of 3d  printed molds for fabricating the soft actuator. We came up with 2 different designs with varying sizes. One is rectangular and another is cylindrical and we experimented with different dimensions for both the designs. The next step is to fabricate the soft actuators using these molds and a soft material called ecoflex.  
The hardware part involves a microcontroller and designing the circuits for mosfets, solenoids. potentiometers, pump and pressure transducers.
The assembly of solenoids and pump is as follows:

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.2.jpg)
Figure.2: overall hardware

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.3.jpg)
Figure.3: a picture of hardware

The software part involves writing the software to control the mosfets which in turn control the solenoids connected to each of the actuators, take reading from potentiometers to control the movement of soft actuators, and read the pressure sensor to control the actuators without human interaction.

# Main Challenge: soft robotics fabrication

We spent a lot of time of this project on designing and fabricating soft actuators. It was a great challenge for us to not only make the actuators airtight but also fabricate as many of them as possible because they can break easily under high pressure. The procedure of designing and fabricating the actuators are described in the following subsections.  

## Mold Design

Two designs of molds were modeled in SolidWorks and printed using MakerBot 5th generation 3D-printer in RPL. The first design is cylindrical and was modified from a bending actuator model on Soft Robotics Toolkit website [1]. To reduce the friction between soft material and the mold in the de-molding process, we purchased a half cylindrical aluminum rod and cut it into desired length instead of 3D-printing a rod. Figure.4 below illustrates the model of the cylindrical design not including the metal rod. A picture of the printed molds is shown in Figure.5. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.4.png)  
Figure.4: model of cylindrical design

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.5.jpg)
Figure.5: printed cylindrical design

The second design is rectangular. Due to the complexity of the cylindrical design and the wait time to get metal rod and mold release, we simplified the molds into only two pieces. This rectangular design does not require metal rod or mold release; however, it increases the area where soft pieces get stuck together by silicon epoxy, which also increases the chance of breaking under high pressure. The design was printed in two scales for testing: 10 cm and 8 cm in length. The model of this design and picture of printed molds are shown in Figure.6 and 7 below. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.6.png)  
Figure.6: model of cylindrical design

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.7.jpg)
Figure.7: printed cylindrical design

Sometimes the base of 3D-prints bends up using the makerbot at RPL. Because it is critical for the molds to fit into one piece in the end, especially for the cylindrical design, a lot of molds printed end up not useful. And also sometimes it is hard to remove raft from the prints. Thus we have many failed molds. We eventually found out that putting tapes on the 3D printer plate helps preventing bending of the base. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.8.jpg)
Figure.8: all printed molds
