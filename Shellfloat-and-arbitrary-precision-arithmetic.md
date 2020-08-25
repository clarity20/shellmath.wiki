### TL;DR:

Please let me know if you are interested in adding arbitrary-precision arithmetic to 
`shellfloat`! The task would be pretty big relative to the project's size, and 
I will not be undertaking a `shellfloat-2.0` on my own. But if you are working 
on something along these lines or you might like to work on something together, I 
would be happy to hear from you.

### Introduction

`Shellfloat` is a proof-of-concept to show that floating-point arithmetic can in 
fact be implemented in the bash shell exclusively, relying only on built-in operations 
and shell commands while eschewing all external tools such as _awk_ and _bc_.

Arbitrary-precision arithmetic (hereinafter "AP") has been implemented many times in 
many languages. It is an indispensable feature for scientific computation, but _it is_
_not a goal of this project_. Nonetheless, having given the idea some thought I've 
decided to share the following _conceptual outline_ of a possible implementation for
an audience not necessarily already familiar with AP.

### Details

In keeping with common practice in AP implementations, our representation of AP numbers
will take the form of array data structures. Each cell in these arrays will hold an 
integer small enough that the shell can _understand it_ as an integer, allowing us to 
take maximal advantage of the shell's built-in arithmetic capabilities (famously limited,
as they are). But we'll make sure to leave enough room for easy detection and management 
of overflow (_i.e._ "carrying") without further complicating the data structure.

Addition and subtraction are essentially *NO* more challenging to implement for AP 
numbers than for finite-precision decimals.

Fourth-grade multiplication requires us to apply the distributive law to all pairs of 
("big") digits in the multiplier and the multiplicand. We obtain a set of partial 
products, we adjust them to account for place value, and we add to obtain the full 
product. With addition implemented first, this reduces to calling out to our addition API.

### Special challenges of (long) division

Division is the most challenging operation to implement. The familiar fourth-grade 
long division algorithm computes partial quotients digit-by-digit, working left-to-right, 
applying a poor man's predictor-corrector routine at every step. 

In an AP implementation, prediction and correction are complicated by the fact that when 
we represent numbers as arrays of "digits" there is no built-in lookahead to the lower-
order digits. This makes it harder to build a fast predictor-corrector, but for simplicity's
sake we will accept the tradeoff of a "tails-blind" initial estimate. The correction step
will converge to the true next digit of the quotient by calling out to our multiplication
and subtraction routines and reestimating until we achieve convergence.

Here is a numerical example in case it might be helpful. Assume our AP implementation uses
base 10, and consider the two quotients 100/899 and 199/800. (Quotients not of integers 
can be rescaled to quotients of integers.) We choose these two quotients because the 
numerators and denominators have equal orders of magnitude and the same leading digits, but 
the quotients' numerical values differ as far as possible for the given orders of magnitude.

For both quotients, our initial estimate looks only at the leading digits 1 and 8 and guesses 
the quotient starts with 8/1 = 8.

- Techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

### Concluding remarks

Incorporating AP into `shellfloat` is a great capstone idea that would require substantial tearing up 
of the project's floorboards as well as new development work. In addition, many existing test cases 
would be rendered obsolete and new, more difficult ones would arise to command attention. In my opinion 
a `shellfloat` with AP would warrant a version-2.0 designation. 

Please let me know if this subject piques your interest! I must decline to undertake a `shellfloat-2.0`
project on my own, but I will consider collaborations and would love to hear about your own explorations 
in this area.
