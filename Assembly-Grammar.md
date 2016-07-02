# Lexical

	punctuation:
	    one of { } ( ) : .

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

	real_fractional_part:
	    . and one or more ascii_digit
	    and optionally real_exponent_part

	real_exponent_part:
	    optionally -
	    and either E or e
	    and one or more  

	identifier:
	    one of identifier_start
	    and one or more of identifier_part

	identifier_start:
	    either letter
	    or _

	identifier_part:
	    either letter
	    or unicode_digit