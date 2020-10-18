The `shellfloat` project would not be complete without a short discussion
of runtime performance.

`shellfloat` was built with efficiency in mind, subject to the constraints of
bash. Cooper lays down a series of bash script optimization techniques in his 
[Advanced Bash Scripting Guide](https://tldp.org/LDP/abs/html/optimizations.html).
In the interest of achieving top performance, we've tried to emphasize these 
principles in the implementation of `shellfloat`.

First and foremost, the `shellfloat` APIs do not call out to external programs.
(After all, we are trying to stretch the limits of what bash can do all by itself!) 
What's different about `shellfloat` is _how high it dares to aim_! The overarching 
idea is that we should be able to avoid calculator programs by breaking down the 
inputs and "integer-izing" the parts for use with the native "double-parentheses" 
operator, with some string manipulation thrown in around the rough edges.

Our toolbox for addressing the requisite string manipulation begins with the `printf` 
builtin, the `+=` operator and in-place string construction. Add to these the regex 
match operator `~=` and its unsung companion, the shell variable `BASH_REMATCH`. We 
round out the toolkit with the family of quick-edit string operators such as `${s/x/y}`, 
`${s##x}` and the like. In this way we avoid `cut`, `sed`, `grep`, _et al._ altogether.

Incidentally, certain techniques
fasder



eval: making the common case fast

Compare e_demo to a C equivalent

Name some techniques to avoid calling out to other programs
    file I/O not an issue in this library. Refer to "fasder" to see what I've done in other situations: a rotating pair (n-tuple) of files > renames 
        when speed is the most critical factor
Bash's gross insufficiency at parameter pass-and-return necessitates an alternative
    Typical answer is subshelling
    Faster answer: use global storage

Various discoveries through timing / profiling
    'printf -v' didn't appear to be any slower than brute-force string construction
    builtin string manipulations can be slow for moderate-to-long strings. Regex matching and BASH_REMATCH manipulation are always competitive 
       alternatives.
Why I didn't use a "real" profiler

Intractable bottlenecks: interpreter, warmup ('source') and cache misses
Timing experiments showed the add and divide APIs both take .004ms on minGW over Windows
Timing shows that besides _shf_validateAndParse, there are no obvious candidates for speedup (ie code chunks *inside shellfloat* (not in the demos) -- that almost always take longer than .000ms)
What did I do to achieve the current rate of execution?
    'Make the common case fast': Intuition knew that the argument mgmt functions were exercised many times over in every arithmetic API call
        Minimize evals:
            Used straightup value assignment (not eval) when it will work
            Consolidated the 'evals' if and when they are needed
Given an argument of n, My 'e' demos call those routines 2n+1 times 
I could even look at or profile the bash source code but life is too short...
