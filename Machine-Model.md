The machine is designed for dispersed computing.

# Programs
A program consists of a main function, which defines the entry point and operation of the program itself, and the set of functions that are called from that program.

Since functions cannot return a value, the structure of a program resembles a simple directed graph.

Because the code is distributed throughout a network, all that is needed to run a program is the hash ID of its entry function. The code for the entire program is loaded from the network or local cache.

# Functions
See ([Functions](https://github.com/dougives/cpuem/wiki/Functions)).

# Types
The machine's instruction set allows for a 4-bit data type selection field. Two types are unimplemented. One type is reserved. There are integer, real, and reference types. See ([Data Types](https://github.com/dougives/cpuem/wiki/Data-Types)) for more information.

A notable reference type is the List. Instructions can contain an immediate list of an arbitrary length and type, including a list that contain lists. This allows functions to serve as a source of data. By only pushing immediate values, and calling back a function with the size of this data, functions can look up data across the cache and network by using a hash ID. In this sense, code and data are the same, and both are read-only from outside the calling function.

# Instruction Set
The machine uses a 16-bit, 2-byte aligned instruction set. There are currently three formats of instructions:

* Branch
* Operation
* Function Call

Function call instructions are considered part of a future system instruction format.

For more information on instructions, see ([Instruction Set](https://github.com/dougives/cpuem/wiki/Instruction-Set)).