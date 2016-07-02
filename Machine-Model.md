The instruction set is designed for dispersed computing. It is based around message passing and flooding. Code (and data) is cached globally by every participant.

# Message
A message is similar to a function call. Messages consist of a function identifier and data to be passed to the function. Messages are handled by executing the function's code on that data. Messages can produce more messages asynchronously.

Messages are dispersed across devices in a node 

Delivery of messages depends on the physical environment, so message transfer and execution cannot be explicitly guaranteed. The system image should be expectant of such disruptions.

# Devices
A device is any machine capable of executing the instruction set, including virtual machines. A device is responsible for receiving, transmitting, and internally passing and executing messages. 

# Nodes
Nodes used by users to interact with the system. A node is a single system image for a cluster of devices. Nodes define input and output endpoints for global system messages. Nodes are identified by the cryptographic hash of a public key. Any device loaded with the corresponding private key participates in the cluster. 

Nodes are not directly implemented by the instruction set. Instead, a device is responsible for transferring messages across physical interfaces. Node addresses are used to facilitate this in application software. Node addresses are also used by system software to flood messages across devices.

A single user can use more than one node. Devices can be a part of different nodes at different times. A node simply specifies a single system image.

# Programs
Programs are composed of one or more functions, these functions are identified by a cryptographic hash that is stored in a global cache. Every function has a unique hash that identifies it.

Functions do not return a value, but they can take values as arguments and call other functions with arguments. These kinds of functions are also sometimes called Actors or Actions. Calls to functions are asynchronous; all functions execute in parallel. There is no shared state between functions.

Functions can have one or more words. A word can be a label, number, function name, n