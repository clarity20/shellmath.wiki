Welcome to the shellfloat wiki!

# Some thoughts on arbitrary-precision arithmetic

Shellfloat is a proof-of-concept to prove that floating-point arithmetic can in 
fact be implemented in the bash shell exclusively, relying only on built-in operations 
and shell commands while eschewing all external tools such as _awk_ and _bc_.

Arbitrary-precision arithmetic, while an excellent feature for a general-purpose 
calculator, is not a goal of this project. At the same time, I am not averse to including
this feature in some future iteration. I've thought about doing this, and while I must put
the idea on the back burner I have a rough idea of what it would take.

# Details
- Internal representation of arbitrary numbers
- Challenges of the fifth-grade long division algorithm
- Techniques used elsewhere. See, _e.g._ the wikipedia entry on this subject

# Concluding remarks

If this discussion piques your interest, I would be very happy to learn of it!