According to the chosen topology of pIoT you need to program two types of nodes: the pIoT nodes, that are sensors and actuators you want to deploy, and the Base, that is the gateway that is connected between the server and the other nodes.

# Libraries overview

Let's start with a brief overview of the libraries:
*  nRF24.h: it's the driver of the nRF24L01+ module. In principle you don't need to use it directly
*  pIoT_Protocol.h: it's a small layer on top of nRF24, you need to use it for the communication among the nodes
*  pIoT_Energy.h: it's used for power management in those nodes that run on a battery
*  pIoT_JSON.h: is used by the base to communicate with the server

# Programming a sensor

So let's say you want to program a sensor, that is something that typically measures a signal and sends the value to the Base. You may have sensors that do this periodically, and sensors that may want to do this when the signal changes.

Let's start with the periodic sensor.
Open the example provided in examples/Sensor. You have access to it from the Arduino IDE under the Examples menu.

Let's go through the code:

First the imports. In our case we need the SPI library, that is required to make the communication with the nRF24 chip work, the communication libraries and the energy library:

```C
#include <Arduino.h>
#include <SPI.h>
#include <nRF24.h>
#include <pIoT_Energy.h>
#include <pIoT_Protocol.h>
```

Now let's setup the node. In the setup() function we need to call:
```C
long nodeAddress = 1234;

void setup() {
  startRadio(9, 10, nodeAddress);
}
```
where 9 is the pin used for chip enable (CE), 10 for chip select (CS) and nodeAddress is the node assigned to the node. Please note that the nodeAddress is represented as a long, with sign.
The value 0 is not allowed, as it may be produced by noise, all other values are accepted.
Given that the long is signed, you can, for instance, assign positive numbers to sensors and egative numbers to actuators, but that's completely up to you.
The startRadio function returns true if everything went right, and false if some problem occurs, it is advisable to check the success of this call before going on.

Until now it was pretty simple, wasn't it?

Then we need to model the message that we want to send to the Base.
I would always recommend to send a message with information about the node itself, like how much battery it has left, how many packets were lost etc. This information, even if it's not mandatory, it's very useful for debugging and alerting, for example, when batteries are going low.

So let's model the "Hello" message with a struct:
```C
unsigned int helloMsgType = 1;
struct helloMessage {
  float internalTemp;
  float internalVcc;
  unsigned long operationTime;
  unsigned long sentMsgs;
  unsigned long unsentMsgs;
  unsigned long receivedMsgs;
};
```
You need to specify an identifier of the message (in this case 1) and the fields it carries. Here we have chosen to send the internal temperature of the chip, the voltage measured in the microcontroller, the time it has been switched on and how many messages were sent and acknowledged, sent and not acknowledged and received.

We can use the pIoT library to get all this information, there are functions made for the purpose.
Let's see how to send this message: in the loop() function we can write:

```C
helloMessage hm;
hm.internalTemp = getInternalTemperature();
hm.internalVcc = getInternalVcc();
hm.operationTime = (millis() / 1000) + getTotalSleepSeconds();
hm.sentMsgs = getSentCounter();
hm.unsentMsgs = getUnsentCounter();
hm.receivedMsgs = getReceivedCounter();
```

now we want to send it:
```C
send(false, BASE_ADDR, helloMsgType, (byte*) &hm, sizeof(helloMessage));
```
here we use the function send(). The parameters are false: that indicates that this message is not boradcasted, BASE_ADDR is the address of the Base node, it's specified in the pIoT_Protocol library, helloMsgType it's the identifier of the message (we chose 1), hm is the message, that needs to be converted to a pointer to bytes, and sizeof(helloMessages) tells how many bytes are used by the message. Be aware that a maximum of 26 bytes is allowed because the nRF24 has 32 length messages maximum, of which 6 are used by the pIoT protocol.

Now let's implement the actual sensing mechanism.
Let's say that we want to send the information about a light, measured with a Light Dependent Resistor (LDR). The message we may want to send is:

```C
unsigned int lightMsgType = 100;
struct lightMessage {
  int intensity;
};
```
It's just an integer with the raw value measured at the ADC where the LDR is connected.
Note that the struct is not needed at all, as it contains just one field, but it doesn't hurt and it's nice to be coherent with the other messages that use structs.
To measure and send it, in the loop() function:

```C
int intensity = analogRead(0);
lightMessage lm;
lm.intensity = intensity;
send(false, BASE_ADDR, lightMsgType, (byte*) &lm, sizeof(lightMessage));
```

Finally, we need to put the node to sleep for some seconds. We want to switch off the nRF24 and the microcontroller:

```C
stopRadio();
sleepUntil(5, 0);
```

sleepUntil() is offered by the pIoT_Energy library and is used to put the microcontroller in a stand-by state with small power consumption. The function shuts everything down a part from the watchdog timer which, about every second, wakes up the controller. If a certain number of seconds has been reached (in our case 5) it wakes up the controller completely.

The second argument of the function is used to wake up the controller if there is a change in some pin. As change we interpret here in digital sense, that is if the signal goes from low to high or viceversa. We will see how to use this in the actuator example.

# Programming an actuator

TBD

# Programming the Base

TBD
