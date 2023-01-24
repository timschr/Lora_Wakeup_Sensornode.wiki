Welcome to the Lora_Wakeup_Sensornode wiki!

What should the Lora_Wakeup_Sensornode be able to do:
* Act as a gateway that is connected to thingsnetwork.
* The gateway opens web server, with functionality: display sensor values, save and send commands (on/off). 
* When the gateway should send a command to a specific node and it is in deep sleep. Then it sends to the cluster head and it forwards the message to the receiver node by OOK, for this the messages must be very short. A command catalog can be defined. (Code 1: Send all sensor values, Code 2: Switch IO1 on/off. Code 3: Establish Wifi connection with sender Node, ...).


Development Methodology:
* Software is used that is available to as many as possible at best open-source.
* Components are very well available and inexpensive
