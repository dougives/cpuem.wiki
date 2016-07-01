There is support for immediate lists of values, and lists of lists(maybe?). 

Lists have a small header, and then a series of entries:

    0      4        
    | type | length 

    32        sizeof(type) + 32       sizeof(type) * length + 32
    | entries | ... | ... | ... | ... |

Lists in lists are in place, i.e.:

    0      4       
    | type | length 

    32       36       64             end of first entry
    | [ type | length | entries... ] |

    end of last entry                end of second entry
    | [ type | length | entries... ] | [ ... ]