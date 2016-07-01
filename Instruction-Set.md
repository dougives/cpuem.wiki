# Formats
## Branch
    0   1    2    3   4    5      6        16
    | 0 | gt | lt | z | eq | sign | offset |

* **gt**: Set flag to test for greater-than inequality.
* **lt**: Set flag to test for less-than inequality.
* **z**: Set flag to use zero as immediate comparison value.
* **eq**: Set flag to test for equality.
* **sign**: Sign bit for offset (branch direction).
* **offset**: Offset from current program counter.

## Operation
    0   1    3     4      8     12      16
    | 0 | 11 | imm | type | opmap | opsel | imm...  

* **imm**: Set to use immediate value for operation. Unset to use stack value for operation.
* **type**: Data-type of operation. See 'Types' subheading.
* **opmap**: Selects one of sixteen operation maps.
* **opsel**: Selects one of sixteen operations from an opmap.
* **imm**: Immediate value following instruction, must be 2-byte aligned.

### Types