**Contents**   
1. [Who is RT4ALL?](#id1)
2. [Motivation](#id2)
3. [What is our APINAME!!](#id3)
4. [What problem does our solution solve?](#id4)
5. [How does APINAME!! accomplish its goals?](#id3)
6. [Future work](#id3)


## Who is RT4ALL?<a name="id1"></a>
RT4ALL (Real Time For All) is a team composed by computer and telecomunication engineers who joined to face the [VII Technological Challenge] (https://etsiit.ugr.es/pages/vii_desafio_tecnologico) of University of Granada:

* Juan Carlos Chaves Puertas: Computer Hardware Engineer 
* Pedro ... : Computer Hardware Engineer
* Lucía Álvarez González: Telecomunication Engineer
* Miguel Guindos Casquel: Mathematicianx
* Cristóbal Ruiz Olivencia: Computer Engineer

The goal of this challenge is to create a distribuited system teleoperated with the capability of controlling the movement of a robot. Thanks to different kinds of sensor and cameras, the design must recopilate information from the environment. The solution would means an important aporte in the Industrial Internet. 

The proposal of RT4ALL to face this challenge is introduced in detail in this wiki. 


## Motivation<a name="id2"></a>
RT4ALL proposal .... cosiste en crear una API que facilitará el desarrollo de sistemas de telepresentacia y control remoto  

## What is our APINAME!?<a name="id3"></a>
In a distribuited environment, it is neccessary to comunicate the different software and hardware component which are connected to the network. Our project consists of an API that allows the remote control of a distributed operating system from a server to the different modules that are intended to manage. For this, we have made use of the technology RTI Connect DDS developed by [RTI](https://www.rti.com/). Thanks to its architecture which is completely decentralized, applications automatically discover each other and communicate peer-to-peer. Connecxt DDS does not require does not require any centralized message brokers, services or servers. This not only reduces development, integration and maintenance costs, but also eliminate single points of failure.

APINAME! include an intuitive interface which facilitates the control of the connected devices, offering information that collects of the different sensors as well as the possibility of obtaining video in streaming of each connected device with camera. In addition, through the interface, the user can move the robot remotly.

EXAMPLES AND IVY USE

In this proyect we present XXX examples of use of APINAME!.




## What problem does our solution solve?<a name="id4"></a>


## How does APINAME!! accomplish its goals?<a name="id5"></a>

APINAME! does it by:

* Connecting devices transparently for the user creating a distribuited operating system by using RTI Connect DDS.
* Demonstrating its functionality through different examples.

## Future Work<a name="id5"></a>



