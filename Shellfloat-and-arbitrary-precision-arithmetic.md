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
and subtraction routines and re-estimating until we achieve convergence.

### A numerical example

Assume we have an AP implementation that uses base 10, and consider the quotients 899/100 and 
800/199. (Quotients not of integers can be rescaled to quotients of integers.) Notice that 
the numerators and denominators have equal orders of magnitude as well as the same leading 
digits and furthermore, the quotients' numerical values -- 8.99 and 4.0201..., 
respectively -- differ as far as possible for the given orders of magnitude.

The algorithm starts with an initial estimate of the quotient's leading digit by inspecting
the leading digits of the dividend and the divisor: 8/1 = 8. The correction step will reveal
this estimate is correct in the former case and too great in the latter.


- Techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

### Concluding remarks

Incorporating AP into `shellfloat` is a great capstone idea that would require substantial tearing up 
of the project's floorboards as well as new development work. In addition, many existing test cases 
would be rendered obsolete and new, more difficult ones would arise to command attention. In my opinion 
a `shellfloat` with AP would warrant a version-2.0 designation. 

Please let me know if this subject piques your interest! I must decline to undertake a `shellfloat-2.0`
project on my own, but I will consider collaborations and would love to hear about your own explorations 
in this area.
