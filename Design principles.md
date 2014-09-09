The main objective of this project is:
> To offer a HW design and software tools for building cheap, low power, connected devices that can act as sensors or actuators for the Makers' community

Therefore it offers:

- A **hardware design** that should include both a microcontroller and a wireless transmission module that has to cost less than 5€ in total
- A library for programming the **microcontroller**
- A **server application** for observing data and setting up rules for controlling the devices

The general topology of the network is star-shaped.
<img src="https://github.com/dariosalvi78/pIoT/blob/master/imgs/topology.jpg">

There is a computer, responsible for saving data and controlling all the devices, which is connected to a node that acts as a gateway.
We will call the computer the _server_ from now on and the gateway the _base_.
All other nodes can communicate to the base and among each other.
For the moment only point-to-point communications are foreseen (no network layer).

The nodes exchange messages in binary format, while the communication between the gateway and the server uses JSON.


For the HW the following decisions were taken:

- to use the ATMega328p microcontroller
- to use the nRF24L01 wireless transmission module


For the microcontroller's library the following decisions were taken:

- to be programmed on top of the Arduino libraries
- to implement a low level library for controlling the communication module and a higher level library for sending and receiving messages among nodes
- to implement a library for parsing JSON messages
- to implement a library for controlling the energy consumption of the devices

For the server the following decisions were taken:
- to be programmed in Java
- to embed an object database
- to be able to control the serial port of the machine
- to include a section for viewing all stored data
- to include a section for sending commands to nodes
- to include a section where the user can write rules that act according to received data
