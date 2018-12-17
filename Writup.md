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
