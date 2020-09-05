### TL;DR:

Are you interested in adding arbitrary-precision arithmetic to `shellfloat`? The task 
would be large relative to the project's size, and I've decided not to undertake a 
`shellfloat-2.0` project on my own. But if you are working on something along these lines 
or you might like to work on something together, I would be happy to hear from you.

### Introduction

`Shellfloat` is a proof-of-concept to show that floating-point arithmetic can in fact be 
implemented in the bash shell exclusively, relying only on built-in operations and shell 
commands while eschewing all external tools such as _awk_ and _bc_.

Arbitrary-precision arithmetic (hereinafter "AP") has been implemented many times in many 
languages. It is an indispensable feature for scientific computation, but _it is not a_ 
_goal of this project_. Nonetheless, having given the idea some thought I've decided to 
share the following _conceptual outline_ of a possible implementation for an audience not 
necessarily already familiar with AP.

### Details

### Internal representation of AP numbers

In keeping with common practice in AP implementations, we will store AP numbers as 
arrays of digits in some large base `b` with one digit per cell. `b` should also be 
small enough that the shell can perform _single-digit_ base-`b` arithmetic through 
its built-in capabilities alone. We also want to leave enough room in each digit-cell 
that we can store numerical overflow as-is and defer "carrying" operations until they 
are most convenient.

### Addition, subtraction and multiplication

Addition and subtraction are *NO* more challenging to implement for AP numbers than 
for finite-precision decimals.

Fourth-grade multiplication requires us to apply the distributive law to all pairs of 
("big") digits in the multiplier and the multiplicand. We obtain a set of partial 
products, we adjust them to account for place value, and we add to obtain the full 
product. With addition implemented first, this reduces to calling out to our addition 
API.

### Special challenges of (long) division

Division is the most challenging operation to implement. The familiar fourth-grade 
long division algorithm computes partial quotients digit-by-digit, working 
left-to-right. To determine the correct digit at any step, one applies a poor man's 
_predictor-corrector_ routine: estimate the digit, compute a remainder, and re-estimate 
until the remainder falls between zero and the divisor. We will follow this model.

Now we come to the major challenge of implementing AP. The aforesaid prediction and 
correction are complicated by the fact that when we represent numbers as arrays of 
digits there is no built-in lookahead to the lower-order digits. So our initial 
estimate will be "tails-blind," and the correction step will compute the remainder by 
calling out to our multiplication and subtraction routines and then re-estimate until 
we converge to the correct digit.

### A numerical example

Assume we have an AP implementation that uses base `b = 10`, and consider the quotients 
`q1 = 899/100` and `q2 = 800/199.` (Quotients of terminating decimals can be rescaled 
to quotients of integers.) Notice that the numerators and denominators are of equal 
orders of magnitude and have the same leading digits and furthermore, the quotients' 
decimal equivalents, `q1 = 8.99` and `q2 = 4.0201...`, differ as far as possible for 
the given orders of magnitude.

The algorithm begins by estimating the quotient's leading digit from the leading digits 
of the dividend and the divisor: `8/1 = 8`. More to the point (with place-value shown 
explicitly): `800/100 = 8`. Notice that we are "truncating" the divisor to a smaller (or 
equal) value: `100 <= 100` and `100 <= 199`. Hence this initial estimate of the leading 
digit -- 8 -- is an _upper bound_ on the quotient's true leading digit. Furthermore, it 
is evident from the great disparity in the actual leading digits of `q1` and `q2` that 
for a single "tails-blind" initial estimate, a wide range of true leading digits is 
possible.

### Quick convergence to correct digits

We need to determine the true digit `d` given an initial estimate `M`. Since `d` lies in 
the interval `[0,M)`, we can conduct an exhaustive downward search starting at `M-1`. The 
performance is `O(M) = O(b)` and for small bases `b` (such as `b = 10` in the previous 
example) this is acceptable. But for substantially larger `b`, the `O(lg b)` performance 
of binary search is the clear winner. 

My hypothesis is that we can yet do substantially better than a binary search of `[0,M)` 
for large bases `b`. Let `b = 100` and (to better capture the absence of lookahead) consider 
the family of quotients `32aabbcc / 57xx`. N.B. these are four-digit numbers divided by 
two-digit numbers. The leading digit of the quotient is the integer floor of `32aabb / 57xx`, 
which we can compute exactly in a single step if the dividend is less than INT_MAX. But let
us relax this assumption and approximate: Our initial estimate will be '32aa / 57' which we 
will correct as needed.



Let's 
consider some larger numbers than the above, expressed in a larger base: consider the 
quotients 899,999/100,000 and 800,000/199,999 and use base `b = 1000`. In a larger base, our 
digit-estimates will be more "granular." Notice what happens when we compute a lower bound m 
to complement our upper bound M (already discussed):

    <work out an example. Keep in mind these "six-digit" numbers in base 10 are now two-digit numbers in base 1000,

so the digit estimates will be one-digit numbers that "look like" 3-digit numbers>

We expect it will often obtain that `M-m >> m` (i.e. m will be much closer to M than to 0). 
This narrows our search space from [0,M) to [m,M), yielding benefits no matter how we prune 
down this search space.


- Pay tribute to prior knowledge and techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

### Concluding remarks

AP would be a great capstone feature for `shellfloat`. Limited precision is baked into the current design; a 
substantial tearing up of the floorboards as well as new development work would be required. In addition, 
many existing test cases would be rendered obsolete and new, more difficult ones would arise and demand 
attention. A version-2.0 designation would be appropriate. 

Please let me know if this subject piques your interest! I must decline to undertake a `shellfloat-2.0`
project on my own, but I will consider collaborations and would love to hear about your own explorations 
in this area.
