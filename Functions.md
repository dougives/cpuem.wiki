Functions are blocks of code (machine instructions) that can be directly executed by an instruction set implementation. Each function is identified by a sha256 hash of its code. Functions take arguments in the form of stack data from another function. 

Functions do not return values. This makes them similar to what are usually called Actors or Actions. Functions must pass their hash ID along with their arguments if they wish to receive the result of another function. A convention for this is not defined by the instruction set.

The code of a function is considered immutable. If the code of a function is altered, it is a new function, with a new sha256 hash ID.

The storage of functions is distributed. Local machines must fetch and/or cache functions in order to execute them.

Functions do not share state between themselves. All functions are implicitly executed in parallel, asynchronously. Each function could be considered a thread, in the conventional sense.

## Function Environment
Functions are the basic unit of the machine model. Functions are executed by a stack machine; A function takes its input in the form of a stack. The instructions contained in a function are executed sequentially (in order), but calls to functions do not block the flow of execution. Functions do not have the ability to address memory directly.

A function has 4096 bytes of stack space. Up to 2048 bytes can be passed as an argument. The maximum code size of a function is 4096 bytes, but this may be extended in the future.

![Function Execution Environment](./fnexeenv.png)
	
	Figure 1: Function execution environment.

Function code is read-only. Machine instructions cannot modify their own code during execution.

Stack data is accessed through the use of operations. Every operation acts on the stack. When the contents of the stack exceeds 4 Kbytes, data at the bottom of the stack is lost. This necessitates that function stack be implemented as a circular buffer. An exception or some other notification of a stack overflow may be implemented in the future.

Execution of a function's code starts at 0x000, the top of its stack points to the top of the argument data it was passed. Functions continue to execute until a halting call is made. When the instruction pointer exceeds 0xfff, it will wrap around to 0x000, by and'ing the instruction pointer with 0xfff. Branches outside of 0xfff are also handled this way.  

## Function Calls
Functions are called by specifying the function's hash ID and the number of bytes to copy off the caller's stack as the callee's arguments. The top of the function's stack is set to the top of the passed stack data/arguments. The caller retains the data and the location of the top of its stack.

While functions are identified by a sha256 hash ID, an implementation may wish to replace the 32-byte long function references with shorter IDs that identify the function in a content-addressable cache. But, the 32-byte sha256 hash ID of a called function must always be used in determining a function's own hash ID.

The hash ID of a recursive call is:

	Recursive Function Hash ID:
		(uint256_t)~0

    ... as an array of 8-byte integers:
        uint64_t recursive_hashid[] =
		{
			0xffff_ffff_ffff_ffff,
			0xffff_ffff_ffff_ffff,
			0xffff_ffff_ffff_ffff,
			0xffff_ffff_ffff_ffff,
		}; 

That is, a 256-bit binary field with all bits set.

Functions can halt their execution by calling a function with the hash ID of zero. Later this may be replaced by a dedicated system instruction. The hash ID of a halting call is:

	Halting Function Hash ID:
		(uint256_t)0

    ... as an array of 8-byte integers:
        uint64_t recursive_hashid[] =
		{
			0x0000_0000_0000_0000,
			0x0000_0000_0000_0000,
			0x0000_0000_0000_0000,
			0x0000_0000_0000_0000,
		};

That is, a 256-bit binary field with no bits set.

These values should be used when calculating a function's own hash ID.