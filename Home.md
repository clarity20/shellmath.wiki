Welcome to the shellfloat wiki!

# Some thoughts on arbitrary-precision arithmetic

`Shellfloat` is a proof-of-concept to prove that floating-point arithmetic can in 
fact be implemented in the bash shell exclusively, relying only on built-in operations 
and shell commands while eschewing all external tools such as _awk_ and _bc_.

Arbitrary-precision arithmetic (hereinafter "AP"), while an excellent feature for a 
general-purpose calculator, is not a goal of this project. At the same time, I've 
given the idea some thought and have decided to present an approximate path toward that 
goal here.

# Details
In keeping with common practice for implementations of AP, we plan to use array data 
structures to represent AP numbers internally. Each cell in these arrays will hold an 
integer small enough that the shell can _understand it_ as an integer, allowing us to 
take maximal advantage of the shell's built-in arithmetic capabilities (famously 
limited, as they are). But we'll make sure to leave enough room for easy detection 
and management of overflow ("carrying") without further complicating the data structure.

Addition and subtraction are essentially *NO* more challenging to implement for AP 
numbers than for finite-precision decimals.

Multiplication requires that we *correctly* add the *correct* groups of partial 
products to obtain the full product once we have applied the distributive law to all 
pairs of "big" digits from the AP factors. With addition implemented first, this 
reduces to calling out to our addition API.

# Special challenges of (long) division

Division is the most challenging operation to implement. The familiar fourth-grade 
long division algorithm computes partial quotients digit-by-digit, working left-to-
right. The process of deducing any single digit along the way is a poor man's predictor-
corrector routine. A natural implementation of AP division reproduces this process 
for numbers stored as arrays of digits in some arbitrary (positive integer) base.

To illustrate the challenge of prediction and correction, let's look at some division 
problems. We'll assume the numerators and denominators are "machine" values, that is, 
the decimals terminate. Consider the quotients 100/899 and 199/800. (Quotients of terminating decimals can be converted to quotients of integers.)

- Techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

# Concluding remarks

Incorporating AP into `shellfloat` is a great capstone idea that would require substantial tearing up 
of the project's floorboards as well as new development work. In addition, many existing test cases 
would be rendered obsolete and new, more difficult ones would arise to command attention. In my opinion 
a `shellfloat` with AP would warrant a version-2.0 designation. 

Please let me know if this subject piques your interest! I must decline to undertake a `shellfloat-2.0`
project on my own, but I will consider collaborations and would love to hear about your own explorations 
in this area.
