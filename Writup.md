# Soft Robotics Arm
### ESE 519
### Ritika Gupta and Dan Lin

#
# Introduction

The purpose of this project is to design, fabricate and test a six-segment snake shaped soft actuator array that can be manipulated to reach certain location in coordinates. Each actuator can be controlled individually using the commands from the microcontroller or using a potentiometer for each. This has potential applications in medical domain. For example, in laparoscopic surgery this soft actuator array can replace the rigid material laparoscope to minimize the damage to the patient’s body.  

# System architecture

The process of developing such a system can be divided into three parts: fabrication and mechanical prototyping, electronics, and software. 

The overall system consists of the following components:
- A pump
- 6 soft actuators
- 3 common solenoids and 1 solenoid for each actuator
- 1 potentiometer for each actuator
- 1 pressure transducer

![Figure.1: overall system](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.1.jpg)
Figure.1: overall system

The fabrication part involves designing and experimenting with a range of 3D-printed molds for fabricating the soft actuator. We came up with 2 different designs with varying sizes. One is rectangular and another is cylindrical and we experimented with different dimensions for both the designs. The next step is to fabricate the soft actuators using these molds and a soft material called ecoflex.  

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

## Fabrication

Ecoflex 00-30 from Smooth-on was used to fabricate soft actuators. The general process of fabrication using ecoflex starts with mixing part A and part B thoroughly with a mass ratio of 1:1. Because the ecoflex would be hard to peel off from the molds for cylindrical design, mold release should be sprayed onto the molds. The ecoflex mixture is then poured into molds. The molds with ecoflex sit in a vacuum chamber for 10 minutes under pressure of 40 cmHg. A picture of molds in the vacuum chamber is shown in Figure.9. After that, the molds are taken out and sit on a flat surface for at least 5 hours to let the material cure completely. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.9.jpg)
Figure.9: vacuum chamber

After the ecoflex pieces are taken out from the molds, silicon epoxy is used to stick pieces together. To make the sticking part stronger, exoflex is brushed onto the joint. Another 5 hours is needed for the joint to stick and cure. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.10.jpg)
Figure.10: cylindrical design after sticking

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.11.jpg)
Figure.11: rectangular design after sticking

To make the actuator bend in on direction, a piece of paper is attached to the bottom of the actuator as a strain limiting layer. For rectangular design, the paper is directly added into the mold for the bottom piece after degassing in the vacuum chamber. It is hard to do the same for cylindrical design, thus the paper is added after the actuator body is taken out from the molds: a thin layer of ecoflex is first brushed on to the bottom; then the paper is placed and another layer of ecoflex is brushed on to cover it. The actuator needs to sit for another 5 hours to let the ecoflex cure and make paper stay in place. 

Then tube is attached to the actuator for air pumping. More details on attaching the tube and making the connection airtight are discussed in the next section: Tube Attachment. Ribben is wrapped around the actuator in the end to limit the expanding of the soft body and to convert air pressure to bending curvature as much as possible. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.12.jpg)
Figure.12:  wrapped actuators

## Tube Attachment

A big challenge is to make the system airtight, especially where the soft material and plastic tube attach. A lot of methods were tried and the final attachment uses a 3D-printed ring, hot glue, and heat shrink tubes. The ring is put around the tube and filled with ecoflex, shown in Figure.13.  It sits and cures for 5 hours. Then hot glue and heat shrink tubes are applied to make the connection stronger. 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.13.jpg)     
Figure.13:  rings filled with ecoflex 

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.14.jpg)
Figure.14:  tube connection


# Outcome

![](https://github.com/shdlin1204/ESE-519-project-images/blob/master/Figure.15.jpg)
Figure.15:  final system

The following are our baseline and reach goals:

## Baseline goals:

- Fabricate soft actuators
Design and fabricate a working soft actuator by experimenting with different mold designs of different sizes and shapes developed in solidworks

- Control curvature of a soft actuator with a microcontroller and a pump 
Use the mosfets controlled by a microcontroller and associated software code with it to control the solenoid valves which in turn control the movement of air from the pump to the soft body. 

- Build soft actuator array with five segments, each of which can be individually actuated 
Build an array of five soft actuators connected using tubing and control the curvature of each of them individually using their respective solenoids to control the air flow into them. 

- Manipulate the array to reach a certain point on a map using manual input 
Introduce potentiometers to take user input and feed it into the microcontroller to control the amount of air getting into and out of the soft body from the pump.
	
We have achieved all the baseline goals. We are using an array of 5 soft actuators each of which can be individually actuated using a potentiometer to direct the entire actuator in a particular direction. 

## Reach Goals 

- Location sensing
Location sensing can provide feedback to the system. 

- Inverse kinematics control
Adding in inverse kinematics control to minimize human interaction with the system.

We used pressure sensor to control to get the feedback from the system as to how much we need to move the actuator to make it orient it in a particular direction.


# Reference

[1] Softroboticstoolkit.com, ‘Fiber-Reinforced Actuators’. [Online]. Available: https://softroboticstoolkit.com/book/fiber-reinforced-bending-actuators. [Accessed: 16-Dec-2018].

[2] K. C. Galloway, P. Polygerinos, C. J. Walsh, and R. J. Wood, “Mechanically programmable bend radius for fiber-reinforced soft actuators” in 2013 16th International Conference on Advanced Robotics (ICAR), 2013, pp. 1–6.
