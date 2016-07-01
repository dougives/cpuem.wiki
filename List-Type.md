There is support for immediate lists of values, and lists of lists(maybe?). 

Lists have a small header, and then a series of entries:

    0      4        
    | type | length 

    32        sizeof(type) + 32       sizeof(type) * length + 32
    | entries | ... | ... | ... | ... |

Lists in lists are defined:

    0      4       
    | type | length 

    32       36       64             end of first entry
    | [ type | length | entries... ] |

    end of last entry                end of second entry
    | [ type | length | entries... ] | [ ... ]

Tuples can be implemented as a list of "boxed" single-entry lists; a pair:

    0      4       
    | type | 2 

    32       36  64        end of first entry
    | [ type | 1 | entry ] |

    end of last entry      end of pair
    | [ type | 1 | entry ] |