There are thirteen implemented types, two unimplemented types, and one reserved type. See ([Instruction Set: Types](https://github.com/dougives/cpuem/wiki/Instruction-Set#types)) for the binary encoding of the type selection bits. This article details the binary encoding of the types themselves.

# Value Types
## Integer
Integers can be signed and unsigned. Signed integers are in two's-complement form. Integers can be 8, 16, 32, or 64 bits in size (that is 1, 2, 4, or 8 bytes). Since instructions must be aligned on a two byte boundary, 8 bit integers are stored as 16 bit integers, and are sign-extended if signed.

## Float
Floats can be of size half, single, double, or quad (that is 2, 4, 8, or 16 bytes). Only single and double are implemented. Floats are stored as IEEE-754 specifies.

# Reference Types
## Function
A function reference is a sha256 hash value (that is 32 bytes).

## Node
A node reference is a sha256 hash value (that is 32 bytes).

## List
See list ...

## Reserved
The typecode 0xf is reserved.