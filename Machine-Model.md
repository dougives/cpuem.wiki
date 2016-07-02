The instruction set is designed for dispersed computing. It is based around message passing and flooding. Code (and data) is cached globally by every participant.

# Device
A device is any machine capable of executing the instruction set, including virtual machines. A device is responsible for receiving, transmitting, and internally passing messages.

# Nodes
Nodes used by users to interact with the system. A node is a single system image for a cluster of devices. Nodes define input and output endpoints for global system messages. Nodes are identified by the cryptographic hash of a public key. Any device loaded with the corresponding private key participates in the cluster. 

Nodes are not directly implemented by the instruction set. Instead, 

Programs are composed of one or more functions, these functions are identified by a cryptographic hash and stored in a global cache. 

Functions do not return a value, but they can take values as arguments and call other functions with arguments. These kinds of functions are also sometimes called Actors or Actions. Calls to functions are asynchronous; all functions execute in parallel. There is no shared state between functions.

Functions can have one or more words. A word can be a label, number, function name, n