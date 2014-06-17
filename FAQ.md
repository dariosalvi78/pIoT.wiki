# Frequently asked questions
(or at least those I imagine could be frequent)

### There are dozens of IoT platforms, why pIoT?
There are some good reasons to choose pIoT:
* because of the price. Most programmable boards with radio communication cost more than 20€, building a pIoT node could cost even less than 5€
* for learning. pIoT software and libraries provide you a basic layer of functionalities, the rest is up to you
* because it gives the whole thing, that is, the hardware, the firmware and the server

### Why NOT pIoT?
You shouldn't use pIoT in one of these cases:
* you don't know/like how to program an Arduino
* you don't know/like Java
* you don't want to build a DIY system
* you don't want to run your own server

### Can I buy pIoT nodes?
Not at the moment. But making them is very easy, and you can learn interesting things from it ;)

### I don't want to use the nRF24L01+ radio module, can I use another one?
Yes, but you will need to change the code, specifically the pIoT_Protocol part in pIoT-FW. It shouldn't be hard, but I have never tried it.

### I want to use another server, can I do it?
Yes, but you need to program your base accordingly.

### Can I collaborate?
That would be great! Drop me an email (dariosalvi78 AT gmail) and I'll give you writing access to the repos.
