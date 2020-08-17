Welcome to the shellfloat wiki!

# Some thoughts on arbitrary-precision arithmetic

Shellfloat is a proof-of-concept to prove that floating-point arithmetic can in 
fact be implemented in the bash shell exclusively, relying only on built-in operations 
and shell commands while eschewing all external tools such as _awk_ and _bc_.

Arbitrary-precision arithmetic (hereinafter "AP"), while an excellent feature for a general-purpose 
calculator, is not a goal of this project. At the same time, I am not averse to including
this feature in some future iteration. I've thought about doing this, and while I must put
the idea on the back burner I have a rough idea of what it would take.

# Details
In keeping with common practice for implementations of AP, we plan to use array data structures 
to represent AP numbers internally. Each cell in these arrays will hold an integer small
enough that the shell can understand it as an integer, with enough room left over for easy detection 
and management of overflow ("carrying").

Addition and subtraction are essentially *NO* more challenging to implement for AP numbers than for
finite-precision decimals.

Multiplication requires that we *correctly* add the *correct* groups of partial products 
to obtain the full product once we have applied the distributive law to all pairs of "big" digits 
from the AP factors. With addition implemented first, this reduces to calling out to our addition API.

Division is the most challenging arithmetic operation to implement. We will rely on the fifth-grade 
long division algorithm which computes partial quotients, digit-by-digit working from the most to the 
least significant digit in the dividend.


- Techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

# Concluding remarks

If this discussion piques your interest, I would be very happy to learn of it!