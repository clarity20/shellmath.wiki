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

### Internal representation of AP numbers

In keeping with common practice in AP implementations, we will store AP numbers as 
arrays of digits in some large base `b` with one digit per cell. `b` should also be 
small enough that the shell can perform _single-digit_ base-`b` arithmetic through 
its built-in capabilities alone. We also want to leave enough room in each digit-cell 
that we can represent digit overflow as-is and defer "carrying" operations until they 
are most convenient.

### Addition, subtraction and multiplication

Addition and subtraction are essentially *NO* more challenging to implement for AP 
numbers than for finite-precision decimals.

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
calling out to our multiplication and subtraction routines and re-estimate until we
converge to the correct digit.

### A numerical example

Assume we have an AP implementation that uses base `b = 10`, and consider the quotients 899/100 
and 800/199. (Quotients not of integers can be rescaled to quotients of integers.) Notice that 
the numerators and denominators have equal orders of magnitude as well as the same leading 
digits and furthermore, the quotients' numerical values -- 8.99 and 4.0201..., 
respectively -- differ as far as possible for the given orders of magnitude.

The algorithm begins by estimating the quotient's leading digit from the leading digits of 
the dividend and the divisor: 8/1 = 8. This initial estimate is an _upper_ bound on the 
quotient's leading digit, because we are using a "truncated" divisor smaller than the actual 
divisor. The correction step will carry out the familiar multiply-and-subtract of long 
division, adjust the estimate if necessary based on the remainder, and repeat the 
procedure with the updated estimate until we have convergence.

### Converging to the true quotient

Given an initial estimate M of the leading digit, we need to determine the true digit d. 
Since d lies in the interval [0,M), a brute-force (exhaustive) downward search starting at 
M-1 will eventually reveal the answer, and for small bases `b` the performance will be 
acceptable.

But we are designing for much larger values of b.

Binary search is a fairly good choice of algorithm, offering O(lg M) run time.
And since we are designing for computation in a large base, M can be large, and a naive 
exhaustive search would be prohibitively slow.

My hypothesis is that we can even do substantially better than binary search of [0,M). Let's 
consider some larger numbers than the above, expressed in a larger base: consider the 
quotients 899,999/100,000 and 800,000/199,999 and use base `b = 1000`. In a larger base, our 
digit-estimates will be more "granular." Notice what happens when we compute a lower bound m 
to complement our upper bound M (already discussed):

    <work out an example. Keep in mind these "six-digit" numbers in base 10 are now two-digit numbers in base 1000,

so the digit estimates will be one-digit numbers that "look like" 3-digit numbers>

We expect it will often obtain that `M-m >> m` (i.e. m will be much closer to M than to 0). 
This narrows our search space from [0,M) to [m,M), yirlding benefits no matter how we prune 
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
