Instructions are 16-bit, 2-byte aligned.

# Formats
## Branch
    0   1    2    3   4    5      6        16
    | 0 | gt | lt | z | eq | sign | offset |

* **gt**: Set flag to test for greater-than inequality.
* **lt**: Set flag to test for less-than inequality.
* **z**: Set flag to use zero as immediate comparison value.
* **eq**: Set flag to test for equality.
* **sign**: Sign bit for offset (branch direction).
* **offset**: Offset from current program counter, in two byte steps. (i.e. offset in bytes = offset << 1)

## Operation
    0   1    3     4      8       12      16
    | 0 | 11 | imm | type | opmap | opsel | immval...  

* **imm**: Set to use immediate value for operation. Unset to use stack value for operation.
* **type**: Data-type of operation. See 'Types' subheading.
* **opmap**: Selects one of sixteen operation maps. See 'Opmap' subheading.
* **opsel**: Selects one of sixteen operations from an opmap.
* **immval**: Immediate value following instruction, must be 2-byte aligned.

### Types
Types are represented by a four bit field, allowing up to 16 types. Fifteen are in use. Numerical types have a two bit size selection field. Possible integer sizes are 1, 2, 4, and 8 bytes. Possible floating point sizes are half, single, double, and quad -- but only single and double are implemented. Integers have an additional bit flag to indicate signedness.

* 0: Integer.
    - Sign bit flag.
        + Two bit size selection.
* 1: Other.
    - 0: Float.
        + Two bit size selection.
    - 1: Reference.
        + 00: Function.
        + 01: Node.
        + 10: List.
        + 11: Reserved.

### Opmaps
There are sixteen opmaps available. Each opmap specifies a set of sixteen instructions, for a maximum of 256 instructions. There is only one opmap defined:

    default opmap:
	
	       |   00   |   01   |   10   |   11   |
	    00 |  nop   |  swap  |  dup   |  drop  |
	    01 |   +    |   -    |   *    |   /    |
	    10 |   &    |   |    |   ~    |   ^    |
	    11 |   <    |   >    |   <<   |   >>   | 

## Message
    0   1      3   4     5         16
    | 1 | rsvd | 0 | imm | argsize | immfn...

* **rsvd**: Reserved for expansion.
* **imm**: Set to use immediate function reference for operation. Unset to use stack value for function reference.
* **argsize**: Sets the size in bytes of stack data to send as an argument.
* **immfn**: Immediate function reference following instruction, must be 2-byte aligned.
