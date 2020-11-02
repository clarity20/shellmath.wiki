### TL;DR:

Are you interested in doing arbitrary-precision arithmetic in bash? `Shellfloat` can be
enhanced to accommodate it, but the task would be large relative to the project's current 
size. If you are working on something along these lines or you might like to work on 
something together, please reach out to me. I would be happy to hear from you.

### Introduction

`Shellfloat` is a proof-of-concept to show that floating-point arithmetic can in fact be 
implemented in the bash shell exclusively, relying only on built-in operations and shell 
commands while eschewing all external tools such as _awk_ and _bc_.

[Arbitrary-precision arithmetic (hereinafter "AP") has been studied in depth and implemented 
 many times in many languages.](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic)
 It is an indispensable feature for scientific computation. 
What follows is a _conceptual outline_ of one possible approach in `shellfloat`. Readers 
experienced with AP and/or algorithms will please indulge my attempts to err on the side 
of accessibility.

### Details

### Internal representation of AP numbers

In keeping with common practice in AP implementations, we will store AP numbers as 
arrays of digits in some large base `b` with one digit per cell. At the same time, in
order best to leverage the shell's built-in arithmetic operators `b` should be _small_ 
enough that the built-ins alone can perform _single-digit_ arithmetic in base-`b`. 
Finally, for simplicity's sake we want to leave enough room in each digit-cell that 
we can "pencil in" numerical overflow and defer "carrying" until it is most convenient.

### Addition, subtraction and multiplication

Addition and subtraction are no more challenging to implement for AP numbers than 
for finite-precision decimals.

Fourth-grade multiplication requires us to apply the distributive law to all pairs of 
("big") digits in the multiplier and the multiplicand. We obtain a set of partial 
products, we adjust them to account for place value, and we add to obtain the full 
product. With addition implemented first, this reduces to calling out to our addition 
API.

### Special challenges of (long) division

Division is the most challenging operation to implement. The familiar fourth-grade 
long division algorithm computes _partial quotients_ digit-by-digit, working 
left-to-right. To determine the correct digit at any step, one applies a poor man's 
_predictor-corrector_ routine: estimate the digit and compute a remainder. If the 
remainder is not between zero and the divisor, adjust the estimate and recalculate.
Move forward to the next digit and repeat. We will follow this model.

In AP arithmetic the aforesaid prediction and correction are complicated by the fact 
that the partial quotients' numerators and denominators can be too large for us to
divide them directly through the built-in division operator. We will not attempt to
call our own division routine here because recursion is hard to implement and can be 
slow. Instead we will estimate the partial quotient with quotients of much smaller 
numbers.

### A numerical example

Suppose we are working in base `b = 10^3 = 1000`. Consider a quotient `Q` that **begins**

                                         _______________________
             Q =        779 080 421 ...  )  123 456 789 332 ... 

Let `d1` denote the first digit of `Q`. `d1` will be placed above `332`, the fourth 
digit of the dividend. This digit is the integer floor of the _partial_ quotient

                    123 456 789 332
             PQ =   ---------------  ,
                      779 080 421 

whose terms might be too large for the built-in division operator. We will estimate `PQ` 
with round numbers easily reduced to smaller terms. Round up and down as appropriate 
to see that 

             123 456 000 000            123 457 000 000
             ---------------  <  PQ  <  ---------------  .
               780 000 000                779 000 000

Reducing, 

             123 456            123 457
             -------  <  PQ  <  -------  .
               780                779

Since the terms in this reduction will never be larger than two digits in base `b`, we 
can evaluate these bounds with single calls to the built-in division operator as long 
as `b` is reasonably small; specifically, `b*b < INT_MAX`. Doing this we find that 

             d1 = floor(PQ) = 158 .

If the upper and lower bounds on `PQ` are ill-conditioned (_e.g._ the denominators
are 3 and 2 instead of 780 and 779), the interval they represent can be wide. 
The digit `d1` can then be found by binary search, or the technique can be retried by 
rounding and cancelling on base-10 alignment rather than base `b`.

### Concluding remarks

AP would be the icing on the cake for `shellfloat`. Finite precision is baked into the current design; 
substantial tearing up of the floorboards and significant greenfield development would be required to make it 
work. In addition, many existing test cases would be rendered obsolete and new, more difficult ones would 
arise to demand our attention. A version-2.0 designation would be appropriate for such an undertaking. 

Please let me know if this subject piques your interest! I must decline to undertake a `shellfloat-2.0`
project on my own, but I will consider collaborations and would love to hear about your own explorations 
in this area.
