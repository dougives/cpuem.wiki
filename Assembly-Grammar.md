# Lexical

    whitespace:
        one or more of whitespace_character

    whitespace_character:
        either one of unicode class Zs
        or one of \t \v \f

    punctuation:
        one of { } [ ] ( ) , . : - 

    ascii_digit:
        one of 0 1 2 3 4 5 6 7 8 9

    hexadecimal_digit:
        either ascii_digit
        or one of a b c d e f

    unicode_digit:
        one of unicode class Nd

    letter:
        one of unicode class Lu Ll Lt Lm Lo or Nl 

    integer_literal:
        optionally -
        and either decimal_integer_literal
        or hexadecimal_integer_literal

    decimal_integer_literal:
        one or more of ascii_digit

    hexadecimal_integer_literal:
        either 0x or 0X
        and one or more of hexadecimal_digit

    real_literal:
        optionally -
        and one or more ascii_digit
        and optionally real_frational_part
        and optionally real_exponent_part

    real_fractional_part:
        . and one or more ascii_digit

    real_exponent_part:
        either E or e
        and optionally -
        and one or more ascii_digit

    list_literal:
        [
        and optionally one or more list_delimited_element_literal
        and list_element_literal
        and optionally ,
        and ]

    list_delimited_element_literal:
        list_element_literal
        and ,

    list_element_literal:
        either list_literal
        or integer_literal
        or real_literal
        or function_name
        or node_name

    identifier:
        one of identifier_start
        and one or more of identifier_part
		and not keyword or data_type

    identifier_start:
        either letter
        or _

    identifier_part:
        either letter
        or unicode_digit

    label_name:
        identifier

    function_name:
        identifier

    node_name:
        identifier

    branch_type:
        br
        and optionally one of gt lt
        and optionally eq
        and optionally z

    data_type:
		one of 
			byte 		sbyte 	int 	uint
			long 		ulong 	float 	double 
			function 	node	list	

	keyword:
		one of
			halt

# Syntactic

    program:
        function*

    function:
        function_name '{' word* '}'

    word:
        label 
		| operation 
		| branch 
		| literal 
		| datatype
		| keyword

    label:
        label_name ':'

    operation:
        one of the tokens listed in the opmaps

    branch:
        branch_type '.' label_name

    literal:
        integer_literal 
        | real_literal 
        | list_literal
        | function_name
        | node_name

# Example
The following assembly source code tests if the top byte of the stack is 7. If so, it sends a C-style boolean value to testfn():

	testfor7
	{
		byte 7 breq.is7
			int 0 br.calltest
		is7:
			int 0 ~

		calltest:
			testfn(4)
		
		halt
	}