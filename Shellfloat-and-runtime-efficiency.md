The project's main point is the functionality it implements.
That said, a few remarks about performance would be nice.

Give citations attesting that bash is not "made" for fastness.

Natural slowness of runtime interpretation before execution 
Compare e_demo to a C equivalent
Cite Mendel Cooper's thoughts on optimizing.

Name some techniques to avoid calling out to other programs
    sed, grep, awk for string manip --> builtin string operators ${a//foo/bar} or brute force string construction with a=$b$c"."$d and while loops over a+=$x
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
