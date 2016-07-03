The instruction set is designed for dispersed computing.

# Programs
A program consists of a main function, which defines the entry point and operation of the program itself, and the set of functions that are called from that program.

# Functions
Functions are blocks of code that can be directly executed by an instruction set implementation. Each function is identified by a sha256 hash of its code. Functions take arguments in the form of stack data from another function. 

Functions do not return values. This makes them similar to what are usually called Actors or Actions. Functions must pass their hash id along with their arguments if they wish to receive the result of another function. A convention for this is not defined by the instruction set.

The code of a function is considered immutable. If the code of a function is altered, it is a new function, with a new sha256 hash id.

The storage of functions is distributed. Local machines must cache functions in order to 

## Function Environment
Functions are the basic unit of the machine model. 